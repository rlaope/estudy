# Ergo

Ergo는 어떤 모델인가?
- 2026년 12월 1일 AWS re:Invent에서 공개된 **Amazon 최초의 오픈웨이트 프런티어 모델**이다. 만든곳은 Amazon Frontier Model Research (FMR)이다.
- 용도는 **소프트웨어 엔지니어링과 오래 걸리는 에이전트 작업**이다. 텍스트만 다루고 이미지는 못 읽는다
- 추론(reasoning)을 항상 한다. 켜고 끄는 모드가 없어서 쉬운 질문에도 출력 토큰을 더 쓴다.
- 라이선스는 무료이고 상업적 사용과 파인튜닝 재배포가 허용된다 정책 준수 조건시
- Amazon Bedrock에서는 입력 100만 토큰당 1달러 출력 100만 토큰당 3달러고 Trainium3에서 초당 400tok/s로 서빙됐다 하더라

| 항목 | 값 |
|---|---|
| 전체 파라미터 | 약 1.1T (vLLM 집계 1,105.6B) |
| 토큰당 활성 파라미터 | 약 55B (전체의 5%) |
| 레이어 수 | 64 (0번은 dense, 1~63번은 MoE) |
| hidden size | 8,192 |
| attention | GQA, query head 64개, KV head 8개, head dim 128, QK-norm |
| attention 배치 | 3:1 — sliding window(512토큰, RoPE) 48층 + global(NoPE) 16층 |
| MoE | routed expert 256개 중 8개 선택 + shared expert 1개 |
| expert 구조 | non-gated ReLU², expert 출력마다 RMSNorm |
| router | sigmoid top-k, DeepSeek식 load balancing, routed scaling 2.83 |
| residual | FP32 residual stream, 학습되는 채널별 게이트로 섞기, sandwich norm |
| vocabulary | 262,144 |
| context | 1,048,576 토큰 (출력 최대 131,072 포함) |
| 배포 정밀도 | MXFP4(626 GB, 기본), MXFP8(1.17 TB), BF16(2.22 TB) |
| speculative decoding | 별도 공개된 5층 DSpark draft |

1. **sliding window가 512토큰으로 아주 짧다.** 대신 4층마다 한 번 전체를 보는 글로벌 층을 뒀다
2. **글로벌 층에는 위치 인코딩이 아예 없는 NoPE 구조고 위치 정보는 local 층의 RoPE가 맡는다**
3. **expert가 SwiGLU가 아니라 ReLU²이다.** 행렬이 3개에서 2개로 줄어든다
4. **expert 출력마다 RMSNorm을 건다** 흔치 않은 선택이고 서빙 커널 설계에 영향을 준다.
5. **residual stream을 FP32로 두고 학습되는 게이트를 섞는다** 64층을 쌓아도 값의 크기가 안정되도록 한 장치다.

<br>

## 전체 구조

> 64개의 블록이 쌓아였고 각 블록은 attention -> FFN(MoE) 순서, 4번째 블록마다 어텐션 종류가 바뀌는 구조다.

### 블록 배치 

```
레이어 번호:   0    1    2    3    4    5    6    7   ...  63
attention :  SWA  SWA  SWA  GLB  SWA  SWA  SWA  GLB  ...  GLB
FFN       :  Dense MoE  MoE  MoE  MoE  MoE  MoE  MoE  ...  MoE

SWA = 512토큰 sliding window attention (RoPE)
GLB = 전체 context global attention (NoPE)
```

정확히 어느 위치마다 global인지는 config의 `global_attention_every_n_layers: 4`로 정해진다. 위 그림은 4개마다 1개라는 비율을 보여주는 것이고 실제 인덱스는 구현 코드에서 확인하자


### 블록 하나의 계산 흐름

```
입력 h  (FP32 residual stream)
 │
 ├─ x = pre_norm(h)                      RMSNorm
 ├─ x = attention(x)                     SWA 또는 global
 ├─ x = post_norm(x)                     RMSNorm (sandwich norm)
 ├─ h = g × x + √(1 - g²) × h            학습되는 게이트로 섞기 (5장)
 │
 ├─ x = pre_norm(h)
 ├─ x = FFN(x)                           레이어 0은 dense, 나머지는 MoE
 ├─ x = post_norm(x)
 └─ h = g' × x + √(1 - g'²) × h
```

일반적인 transfomrer는 `h = h + attention(norm(h))` 처럼 그냥 더한다. Ergo는 **블록 출력에도 norm을 한번 더 걸고(sandwitch norm), 더할때는 비율을 학습한다는 점이 다르다.**

### 파라미터

config 값으로 직접 계산해보면 이렇다.

| 부품 | 계산 | 파라미터 |
|---|---|---|
| routed expert | 63층 × 256개 × (8192×4096×2) | 약 1,082B |
| attention | 64층 × 약 151M | 약 9.7B |
| shared expert | 63층 × (8192×8192×2) | 약 8.5B |
| embedding + LM head | 262,144 × 8,192 × 2 | 약 4.3B |
| 0번 dense FFN + router 등 | | 약 0.7B |

전체의 98퍼센트가 routed expert로 그래서 배포 체크포인트도 routed expert만 mxfp4/mxfp8로 줄이고, attention과 shared expert는 bf16, embedding과 LM head는 FP32로 둔다.

토큰 하나가 실제로 쓰는 파라미터는 routed expert 8개분 (약 33.8B) 
+ shared expert(8.5B) + attention(9.7B) + LM head(2.1B) + 나머지 약 55B로 공식 수치로 나온다.

<br>

## Attention 1: 3:1 sliding window + global

> 4층중 3층은 최근 512 토큰만 보고 1층만 전체를 보는 구조, 긴 context의 kv cache를 global 16층만 감당하게 만드는 설계

### sliding window attention(SWA)

일반 attention은 지금 토큰이 **앞의 모든 토큰**을 본다. sliding window attetnion은 바로 앞 w개 토큰만 본다. ergo는 w = 512

```
토큰 위치:      ... 9,487  9,488  ...  9,999  [10,000]
global 층:     전부 봄 ───────────────────────────→
SWA 층:                      9,488 ~ 9,999만 봄 → (512개)
```

### 왜 이렇게 설계했는가

kv cache는 지금까지 본 토큰들의 k, v만 저장해두는것인데 토큰 하나, 레이어 하나당 크기는 이렇다

```
KV head 8개 × head dim 128 × (K와 V) 2 = 2,048개 숫자
BF16(2 byte)이면 4 KiB, FP8(1 byte)이면 2 KiB
```

만약 64층 전부 global 이였다면 (BF16)

```
4 KiB × 64층 = 토큰당 256 KiB
1M 토큰이면 256 GiB   ← 요청 하나에 GPU 몇 장 분량
```

ergo처럼 글로벌이 16층 뿐이라면

```
global: 2 KiB × 16층 = 토큰당 32 KiB → 1M 토큰이면 32 GiB
SWA   : 512토큰까지만 저장하면 됨 → 길이와 무관하게 고정
        (FP8 기준 48층 × 512토큰 × 2 KiB ≈ 48 MiB)
```

sglang 팀의 계산도 같은데 fp8 kv에서 global 토큰당 32kib, 1m 토큰에서 약 32 gib가 들고 전부 global의 128 gib가 든다. SWA 층은 시퀀스당 48 MiB로 고정이다. 긴 context에서 kv cache가 4분의 1로 줄어드는 샘이다.

### window 512

이 값은 꽤 짧은 값이다 다른 모델과 비교해본다면 

| 모델 | local:global | window |
|---|---|---|
| gpt-oss | 1:1 | 128 |
| **Ergo** | **3:1** | **512** |
| Gemma 3 | 5:1 | 1,024 |
| Cohere Command A | 3:1 | 4,096 |

window가짧을수록 swa층은 싸지긴하는데 멀리 있는 정보는 전부 global 층에서만 전달된다

ergo는 local은 정말 가까운 문맥만, 먼 문맥은 global에게 맡긴다는 쪽으로 역할을 강하게 나눈 설계다

### linear attention 하이브리드와 무엇이 다른가

같은 시기 Qwen3.5, Kimi Linear 같은 모델은 linear attention 3층 + full attention 1층을 쓴다. 겉보기 비율은 3:1로 같지만 성격이 다르다.

| | Ergo (SWA + global) | linear attention 하이브리드 |
|---|---|---|
| 싼 층이 기억하는 범위 | 최근 512토큰만, 정확하게 | 처음부터 전부, 압축해서 |
| 싼 층의 메모리 | 512토큰분 KV (고정) | 고정 크기 state 행렬 |
| 커널/인프라 | 기존 attention 커널 그대로 | 전용 커널 필요 |
| prefix caching, speculative decoding 롤백 | 일반 attention과 같아서 쉬움 | state 때문에 까다로움 |

Hacker News 등에서는 "진짜 sparse/linear attention이 아니라 SWA + dense global이라 긴 context에서 kv 부담이 크다" 는 비판도 나왔다. 반대로 보면 검증된 어텐션만 써서 서빙 인프라가 단순하다는 장점이 있다. 실제로 sglang의 prefix cache 적중률이 99퍼대로 나왔다.

<br>

## Attention 2: global 층은 NoPE, local은 RoPE

> 위치 정보는 가까운 거리를 보는 local 층이 맡고, global 층은 위치 신호 없이 내용만으로 찾는다.

### RoPE와 NoPE

- **RoPE:** q와 k를 위치에 따라서 회전시켜 두 토큰의 내적이 얼마나 떨어져있는지 영햐응ㄹ 받게 만든다
- **NoPE(No Positional Encoding):** 위치 인코딩을 아예 안넣는다. casual mask(앞만 보기) 때문에 모델이 위치를 간접적으로 알 수는 없다.

### global 층에서 위치 정보를 빼는 이유

RoPE는 학습 때 본 길이보다 긴 위치에서 성능이 흔들리기 쉽다. 회전 각도가 처음 보는 범위로 넘어가기 때문이다 1m context를 목표로 하는데 global 층에서 RoPE를 쓰면 이 문제가 정면으로 생기게 된다.

ergo는 역할을 나눈것이다

- **local(SWA층):** 512토큰 안쪽만 보니까 RoPE 위치가 항상 0 ~ 511 범위다 같은 외삽 문제가 없다. 어순, 가까운 구조 같은 위치정보는 여기서 처리한다
- **global(NoPE):** 위치 신호 없이 이 내용과 관련된 토큰이 어디 있든 찾는것에 집중한다 위치 인코딩이 없으니 컨텍스트가 길어져도 처음보는각도같은 문제는 없다

이 조합은 ergo가 처음은 아닌데, cohere command A (3:1 SWA RoPE + global NoPE), Llama4(iRoPE, 4층마다 NoPE global 층)가 비슷한 방식을 썼다

참고로 sglang 문서에서는 local층을 RoPE를 GPT-J방식 (인접한 두 차원을 짝지어 회전) 이라고 적혀있다 직접 구현하거나 다른 프레임워크로 옮길때는 RoPE 방식(GPT-J식 interleaved / GPT-NeoX식 half-split)이 맞는지 꼭 화깅ㄴ하자. 틀리면 에러없이 출력만 이상해진다.

### QK-Norm

모든 층에서 head마다 q, k에 RMSNorm을 거는데 qk 내적값이 너무 커져서 softmax가 한쪽으로 쏠리는 것을 막아 학습을 안정ㅇ시키는 장치다 OLMo2, Gemma 3, Qwen3 등 최근 모델 대부분이 쓴다.

### GQA

query head 64개가 kv head 8개를 나눠쓴다 8개의 쿼리헤드가 kv head 하나를 공유하고 kv head수가 적을수록 kv cache가 작아진다. 64개 전부 kv를 따로 가졌다면 2.2 절의 kv cache가 8배였을 것이다.

<br>

## MoE: 256개 중 8개 + shared 1개

> 토큰마다 router가 expert 256개중에 8개를 고르고 항상 켜지는 shared expert를 하나 더한다. expert는 ReLU² 구조이고, 각 expert 출력에 norm을 건다

### MoE 기본

전문가 256명이 있는 회사다. 일이 들어오면 접수 담당 router가 가장 잘 맞을 전문가 8명을 골라맡기고, 공통 업무를  하는 총무 shared expert 한 명은 매번 같이 일한다. 회사 전체 인원은 많지만 한 건에 일하는 사람은 9명 뿐이다.

이 덕분에 모델 용량은 1.1T긴 한데 토큰당 계싼은 55B 모델 수준이다.

### router: sigmoid top-k

```
1) 입력 x (8,192차원)로 expert 256개 각각의 점수를 계산
2) 점수에 sigmoid → 0~1 사이 값
3) 상위 8개 선택
4) 선택된 8개 점수를 합이 1이 되게 다시 나눔 (renormalize)
5) routed scaling factor 2.83을 곱함
```

- **softmax가 아니라 sigmoid:** 각 expert 점수가 서로 독립적이다. 한 expert 점수가 오르면 다른 expert 점수가 내려가는 경쟁 구조가 아니다. DeepSeek V3가 쓴 방식과 같다.
- **DeepSeek 식 load balancing**: config의 `moe_load_balance_strategy: "deepseek"` 이다. 특정 expert에 토큰이 몰리지 않도록, 선택할때만 쓰는 bias를 expert마다 조정하는 방식 (auxiliary-loss-free)이다. DeepSeek V3에서 쓰인 방식으로, 손실 함수에 별도 항을 넣지않고 균형을 맞춘다.
- **routed scaling 2.83:** config 값은 2.8284...로 정확히 2√2 인데 정규화한 가중치는 합이 1이라 routed 출력이 작아질 수있어 shared expert 출력과 크기를 맞추려고 곱하는 상수라고 보면 된다. deepseek v3는 2.5를 쓴다.

### expert 구조 non-gated ReLU²

대부분의 최신 LLM은 FFN에 SwiGLU를 쓰는데 Ergo는 **ReLU²(ReLU 제곱)**를 쓴다.

```
SwiGLU (Llama, Qwen, DeepSeek 등)
  out = ( SiLU(x W_gate) ⊙ (x W_up) ) W_down      ← 행렬 3개

ReLU² (Ergo)
  out = ( relu(x W_up) )² W_down                   ← 행렬 2개
```

- **행렬 개수가 3 -> 2:** 같은 파라미터로 intermediate size를 더 키울수있고 메모리도 줄어든다
- **ReLU는 음수를 0으로 만든다:** 그래서 중간 활성값에 0이 많고(희소함) 제곱 때문에 큰 값은 더 갖오된다.
- squared ReLU는 Primer(2021) 연구에서 제안됐고, NVIDIA Nemotron 계열 등에 쓰였다. 프런티어급 MoE에서 SwiGLU 대신 쓴 건 눈에 띄는 선택이다

크기는 routed expert 하나가 intermediate 4,096, shared expert가 8,192, 0번 dense층이 32,768 이다.

### per-expert output RMS Norm

ergo만의 특징인데 **선택된 expert 8개 각각의 출력에 RMSNorm(학습되는 scale 포함)을 건 다음** 가중합합이다.

```
일반 MoE:  out = Σ w_i × expert_i(x)
Ergo    :  out = 2.83 × Σ w_i × RMSNorm_i( expert_i(x) )  +  shared(x)
```

공식 설명이 없어서 아직 왜 이렇게 한지는 추정인데: expert마다 출력 크기가 제각각이면 크기가 큰 expert가 결과를 지배하니까 출력마다 norm을 걸면 각 expert의 기여가 router 가중치대로 공정하게 섞인다 64층짜리 깊은 모델에서 학습 안정성에도 도움이 될 것으로 보인다

서빙에 미치는 영향은 일반 MoE 커널은 router 가중치 w_i를 expert 계산 안에 미리 곱해 넣는 최적화를 많이 쓴다 ergo는 norm이 중강네 끼어 있어서 **가중치를 norm보다 앞에 집어넣을 수없다.** vLLM, SGLang이 ergo용으로 MoE 커널(MegaMoE)에 per-expert RMSNorm을 직접 융합해 넣은 이유가 이거다

### 첫 층만 dense

0번 레이어는 MoE가 아니라 큰 dense FFN(intermediate 32,768)이다. 가장 아래층은 모든 토큰에 공통적인 기초처리를 하는 경우가 많아서 여기서는 router 없이 전부 같은 네트워크를 통과시키는게 학습이 더 안정적이라고 알려져있다 DeepSeek V3도 앞 쪽 몇층을 dense로 둔다.

<br>

## Residual: FP32 stream과 학습되는 게이트

> 블록 출력은 그냥 더하지 않고 "새 정보 비율 g, 기존 정보 비율 √(1-g²)"로 섞는다. 64층을 지나도 값의 크기가 커지지 않게 만드는 장치다"

### 일반 residual의 문제

일반 transformer는 블록마다 출력을 그냥 더한다

```
h = h + block(h)
```

64층을 지나면 64번 더해지니까 residual stream의 값의 크기 (분산)가 층을 지날수록 계속 커질 수 있다

그러면 뒤쪽 층의 블록 출력은 상대적으로 작아져서 영향력이 줄게되고 저정밀도에서는 반올림 오차도 커진다

### Ergo 방식

vLLM 설명에 따르면 Ergo는 채널마다 학습되는 값 s를 쓰고 이렇게 섞는다

```
g = sigmoid(s)                              (0~1 사이)
h ← g × post_norm(x) + √(1 - g²) × h
```

왜 √(1 - g²)인가: 두 값의 크기(분산)이 각각 1이고 서로 독립이라면 섞은 결과 분산은 

```
g² × 1 + (1 - g²) × 1 = 1
```

로 항상 1이 유지된다 몇 층을 지나도 residual 크기가 일정하다. 새 정보를 얼마나 받을지는 채널마다 학습된다

숫자로 보면

```
g = 0.6  →  √(1 - 0.36) = 0.8   → 새 정보 0.6, 기존 0.8 (0.36 + 0.64 = 1)
g = 0.28 →  √(1 - 0.0784) ≈ 0.96 → 새 정보는 조금만, 기존은 거의 유지
```

### FP32 residual과 sandwitch norm

- **FP32 residual stream:** 블록 내부 계산은 BF16/MXFP4로 하더라도, 층 사이를 흐르는 residual 값은 FP32로 들고 다닌다, 64번 누적되는 값이라도 정밀도를 아끼지 않은것이다 embedding과 LM head도 FP32이다.
- **sandwitch norm:** 블록 입력(pre-norm)과 출력(post-norm) 양쪽에 RMSNorm을 건다. Gemma 2/3 등에서 쓰인 방식이도 블록 출력 크기를 일정하게 맞춰 5.2의 섞기가 의도대로 동작하게 한다

Amazon은 사전학습에서 96% goodput을 냈고 보도에 따르면 loss spike가 없었다고 밝혔다 pre-expert norm, sandwich norm, 분산 보존 residual, QK-norm이 모두 **깊고 큰 모델을 안정적으로 학습시키기** 쪽을 향한 선택이라는 점을 같이보면 좋다

<br>

## 기타 부품

### 262K vocabulary

vocabulary가 262,144개로 Gemma 3과 같은 크기다. 크면 같은 문장을 더 적은 토큰으로 표현할 수 잇지만, LM head가 커진다 (262,144 x 8,192 ≈ 2.1B 파라미터). 서빙에는 토큰마다 logits 26만개를 계산하고 샘플링해야하므로 speculative decoding으로 여러 토큰을 동시에 검증할 때 부담이 커진다. vLLM이 logits를 여러 GPU에 나눠 샘플링하는 옵션 `--enable-batch-sharded-sampling` 을 따로 넣은 이유다.

### DSpark draft모델

ergo는 speculative decoding용 draft를 별도 체크포인트 (Amazon-FMR/Ergo-dspark, 약 6.48 GB)로 함께 공개했다

- **speculative decoding:** 작은 드래프트가 다음 토큰 여러개를 추측하면 큰 모델이 한 번에 검증해서 맞은데까지 받아드링고 결과 분포는 큰 모델 단독과 같다
- **DSpark:** DeepSeek가 2026년 6월에 공개한 방식으로 블록단위로 여러 토큰을 한 꺼번에 추측하고 가벼운 순차 헤드로 앞 뒤를 맞추며 토큰마다 수락될 확률을 함께 놓아 검증길이를 조정할 수 있다
- **Ergo용 draft:** 5층짜리 작은 모델이고 한 번에 8토큰을 추측한다 target의 embedding과 LM head를 공유한다

모델 카드에 따르면 아래 항목은 공개되지 않았다.

- 사전학습 토큰 수, 데이터 구성
- optimizer, learning rate schedule
- 후속학습 방법(SFT, RL 구성 등)
- 아키텍처 선택 이유에 대한 공식 ablation

<br>

## 서빙

> 서빙 최적화는 SWA 층과 global 층을 다르게 다루기와 MoE를 한번에 처리하기로 요약된다

### 하드웨어 규모

routed expert를 mxfp4로 줄인 기본 체크포인트가 626GB이다. vLLM 기준 검증 구성은 다음과 같다.

| 하드웨어 | 기본 구성 | 병렬화 |
|---|---|---|
| B300 | 8장 1노드 | TP8, EP8 |
| GB300 / GB200 | 2 tray (8 GPU) | DP2 × TP4, EP8 |
| H200 | 8장 1노드 (MXFP4) | DP2 × TP4, EP8 |

로컬 gpu 한두장으로 돌릴 수 있는 모델은 아니다

**병렬화 용어**

- **TP(tensor parallel):** 행렬 하나를 여러 gpu에 쪼개서 계산
- **EP(expert parallel):** expert들을 여러 gpu에 나눠 배치, 토큰을 해당 expert가 있는 gpu로 보내고 dispatch 결과를 다시 모음 combine
- **DP attention:** attention은 gpu 그룹별로 다른 요청을 처리하고 MoE만 전체가 함께 처리

### KV cache를 층 종류별로 다르게

#### vLLM

- global 16층과 draft 5층의 kv만 FP8로 줄이고 SWA 48층은 BF16으로 둔다 이렇게 하면 BF16과 같은 정확도로 kv 용량이 1.91배가 된다
- SWA 층은 512토큰 분만 저장하니 원래 작아서 굳이 정밀도를 낮출 이유가 적다 반면 global층은 context 길이에 비례해 커지니 fp8로 줄이는 효과가 크다.
- `--draft-kv-pool`: draft의 SWA KV를 별도 블록 풀로 분리해서 target의 global 층 그룹에 맞춰 패딩되는 낭비를 없앤다

#### SGLang

- **KV pool을 두 개로 나눈다:** global 16층용 전체 길이 pool과 SWA 48층용 pool이다. SWA pool은 window 밖으로 밀려난 토큰을 바로 해제한다
- prefix cache(Radix Cache)가 두 pool을 모두 아우르고, 에이전트 코딩 워크로드(DeepSWE)에서 적중률 99%대가 나왔다.
- 호스트 메모리로 kv를 내려두는 HiCache를 쓰면 64세션 에이전트 벤치마크에서 적중률이 52.6퍼센트에서 98.2퍼센트로 오르고 스텝 지연은 269초에서 75초쯤으로 줄였다.

### MoE 커널 MegaMoE

blackwell gpu에서는 MoE층 하나를 커널 한 번 실행으로 처리하는 MegaMoE를 쓴다 여기에는 다음이 모두 융합되어 있다

- 토큰 expert가 있는 gpu로 보내고 받기 (EP dispatch/combine)
- MXFP4/MXFP8 routed expert 계산
- **per-expert RMSNorm**
- BF16 shared expert 계산

sglang에서는 이 커널로 bs=32, 135K context 조건에서 1,243 → 2,116 tokens/s가 나왔다
