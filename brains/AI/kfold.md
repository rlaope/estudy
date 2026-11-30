# K-Fold 교차검증과 앙상블

모델을 굽다보면 검증 점수가 0.85에서 0.86으로 올랐다고 좋아햇는데 막상 테스트셋이나 리더보드에서는 오히려 떨어지는 경험을 한 번쯤 하게 된다

이건 모델이 나빠서라기 보다는 검증을 한 번만 해서 운에 휘둘렸기 때문인 경우가 많다

K-Fold와 앙상블은 따로 배우는 경우가 많지만, 실제로는 한 흐름으로 이어지는 기술이다

**데이터를 k조각으로 나눠 번갈아 검증하고, 그 과정에서 만들어진 k개의 모델과 에측을 버리지 않고 앙상블까지 이어서 쓴다.**

검증을 믿을 수 있어야 어떤 모델을 섞을지 고를 수 있고 앙상블을 제대로 하려면 K-Fold가 만들어준 OOF예측이 필요하다 


| 용어 | 뜻 |
|---|---|
| fold | 데이터를 K등분했을 때의 조각 하나 |
| hold-out | 데이터를 train / valid로 딱 한 번만 나누는 방식 |
| CV score | K개 fold 검증 점수의 평균 (또는 OOF 전체로 계산한 점수) |
| OOF (out-of-fold) 예측 | 각 샘플을 "자기가 학습에 안 쓰인 모델"로 예측한 값. 모든 train 샘플에 하나씩 생김 |
| leakage (누수) | 검증용 정보가 학습에 몰래 섞여 들어가는 것. CV 점수를 부풀림 |
| soft / hard voting | 확률을 평균 내는 앙상블 / 다수결로 뽑는 앙상블 |
| stacking | 여러 모델의 OOF 예측을 입력으로 받아 최종 예측을 내는 메타 모델을 학습하는 방식 |
| seed averaging | 같은 설정에서 seed만 바꿔 여러 번 학습한 뒤 평균 내는 것 |

<br>

### 왜 한 번 나눈 검증은 믿기 어려울까

검증셋이 작으면 점수 자체에 오차가 크고, 0.01차이는 모델 차이가 아니라 운일 수 잇다

비유해보면 **모의고사 한 번으로 실력 판단하기**같은거다

모의고사를 딱 한번 보고 나는 85점 짜리 학생이다라고 결론내리는것과 같은데 그 회차에 내가 잘아는 단원이 많이 나왔을수도 있는데 이걸로 바로 결정짓는것은 위험하다. 다섯회차정도를 보고 평균을 내야 실력에 가까운 숫자가 나오지 않겠는가

검증셋도 마찬가지로 데이터 1000개중에 200개를 검증셋으로 때어놓고 정확도가 0.85가 나왔다고 해보자

```
정확도의 표준오차 ≈ √( p × (1 - p) / n )
                 = √( 0.85 × 0.15 / 200 )
                 = √0.0006375
                 ≈ 0.025
```

±0.025, 즉 ±2.5%p 정도는 그냥 **어떤 샘플이 검증셋에 들어갔느냐에 다라 흔들릴 수 있다**라는 뜻이다

이 상황에서 모델 A가 0.85, 모델 B가 0.86이 나왔다고 B가 더좋다고 말할수는 없다. 둘의 차이가 오차 범위 안에 있기 때문이다

### hold-out의 문제 정리

- **점수가 운에 좌우된다:** 어떤 샘플이 검증셋에 들어가느냐에 따라 점수가 달라진다.
- **데이터가 아깝다:** 20%는 학습에 한 번도 쓰이지 못한다
- **분산을 모른다:** 점수가 하나뿐이라 이 점수가 얼마나 흔들리는 숫자인지 알 수 없다.

K-Fold는 이 세가지를 한 번에 해결한다

<br>

## K-Fold 기본 동작

> 데이터를 K등분 -> 한 조각씩 돌아가며 검증, 나머지로 학습 -> K번 반복 -> 점수는 평균, 예측은 OOF라는것으로 모은다

### K=5일때 동작과정

```
데이터:  [ F0 ][ F1 ][ F2 ][ F3 ][ F4 ]

fold 0:  [ V  ][ T  ][ T  ][ T  ][ T  ]  → 모델 0, F0 예측
fold 1:  [ T  ][ V  ][ T  ][ T  ][ T  ]  → 모델 1, F1 예측
fold 2:  [ T  ][ T  ][ V  ][ T  ][ T  ]  → 모델 2, F2 예측
fold 3:  [ T  ][ T  ][ T  ][ V  ][ T  ]  → 모델 3, F3 예측
fold 4:  [ T  ][ T  ][ T  ][ T  ][ V  ]  → 모델 4, F4 예측

(T = 학습, V = 검증)
```

여기서 중요한 성질 두 가지가 생긴다

1. **모든 샘플이 정확히 한 번씩 검증에 쓰인다"** 그래서 F0~F4의 예측을 이어붙이면 train 전체에 대한 예측이 생기는데, 이게 **OOF예측**이다. 
2. **모든 샘플이 K-1번 학습에 쓰인다.** 데이터를 버리지 않는다.

> OOF(Out-of-Fold) 예측이란 K-Fold Cross Validation 과정에서 각 모델이 학습에 사용하지 않은 검증용 데이터(Validation Fold)에 대해 도출한 예측값들의 집합이다.

#### 점수 읽는법

fold별 점수가 이렇게 나왔다고 가정해보자

```
fold 점수 = [0.842, 0.861, 0.853, 0.849, 0.857]

평균      = 4.262 / 5 = 0.8524
편차      = [-0.0104, +0.0086, +0.0006, -0.0034, +0.0046]
표준편차  ≈ 0.0066
```

그래서 이 모델은 CV 0.852 ± 0.007 라고 기록한다

새로운 실험에서 평균 0.854가 나왔다면, 편차가 0.0007 정도인데 0.002 올랐으니 확실히 좋아졌다. 라고 말하기 어렵다

반대로 fold 5개 모두에게 일관되게 올랐다면 꽤 믿을만한 개선이다. 

**평균만 보지말고 fold별로 같은 방향으로 움직였는지를 같이 보는 습관**이 중요하다.

> fold 점수의 평균과 oof 전체로 한 번에 계산한 점수는 살짝 다를 수 있다. 정확도 처럼 샘플별로 더해지는 지표는 거의 같지만 , AUC처럼 순위를 보는 지표는 차이가난다. 어느쪽으로 쓸지 정해두고 일관되게 쓰면 된다.

즉 K-Fold 교차검증이란 머신러닝 모델의 성능을 안정적으로 평가하기 위해 전체 데이터를 K개의 폴드(부분집합)으로 나누고 각 폴드를 한 번씩 검증과 평가용으로 사용하며 나머지 k-1개를 학습용으로 사용해 k번 반복 학습 평가한뒤 평균 점수를 내는 방법이다.

| K | 학습에 쓰는 비율 | 학습 비용 | 특징 |
|---|---|---|---|
| 3 | 67% | 3배 | 빠르지만 각 모델이 데이터를 적게 봄. 무거운 딥러닝 실험용 |
| 5 | 80% | 5배 | 가장 무난한 기본값 |
| 10 | 90% | 10배 | 데이터가 적을 때 (수천 개 이하). 가벼운 모델에 적합 |
| N (LOO) | 거의 100% | N배 | 데이터가 아주 적을 때만. 딥러닝에서는 거의 안 씀 |
 
딥러닝에서는 k값이 사실상 5가 표준이고 모델 하나를 굽는데 하루씩 걸린다면 3도 충분히 합리적인 선택이다.

### 어떤 방식으로 나눠야 하나

> 분할은 모델이 실제로 만나게 될 데이터 상황을 흉내내야한다 그게 안되면 cv점수는 의미가 없다 (cv점수는 변동계수 Coefficeint of Variation으로 평균을 기준으로 데이터가 얼마나 흩어져있는지를 백분율로 나타낸 통계 지표)

| 분할 방식 | 언제 | sklearn |
|---|---|---|
| KFold | 샘플들이 서로 독립이고 라벨이 고르게 분포할 때 | `KFold(shuffle=True)` |
| StratifiedKFold | 분류 문제, 특히 클래스 불균형이 있을 때 | `StratifiedKFold` |
| GroupKFold | 같은 사람·같은 환자·같은 원본 이미지에서 나온 샘플이 여러 개일 때 | `GroupKFold` |
| StratifiedGroupKFold | 그룹도 지키고 클래스 비율도 맞추고 싶을 때 | `StratifiedGroupKFold` |
| TimeSeriesSplit | 시간 순서가 있는 데이터 (미래로 과거를 맞히면 안 될 때) | `TimeSeriesSplit` |
| Multilabel stratified | 멀티라벨 분류 | `iterstrat` 패키지의 `MultilabelStratifiedKFold` |

### StratifiedKFold: 클ㅐ스 비율 맞추기

1,000개 중 양성이 5% (50개)인 데이터를 무작위로 5등분하면 fold마다 양성이 평균 10개씩 들어가지만 운이 나쁘면 어떤 폴드에는 6개 어떤 폴드에는 14개 이런식으로 될 수 있다

양성 6개 짜리를 fold에서 계산한 recall이나 AUC는 거의 의미가 없다. 하나만 맞혀도 점수가 16%씩 움직이니까

StatifiedKFold는 **모든 fold에 클래스 비율이 똑같이 맞춰서** 나눠준다. 분류 문제라면 기본으로 이걸 쓰면 된다.

> `KFold`는 `shuffle`의 기본값이 False이다. 데이터가 라벨이나 날짜 순서로 정렬된 채 저장돼 있으면 fold마다 완전히 다른 분포가 들어간다 `shuffle=True, random_state=...`를 꼭 같이 넣어줘야한다.

### GroupKFold: 같은 출처는 같은 fold로

이 부분이 실전에서 가장 많이 틀리는 곳이다

```
환자 A의 X-ray 3장  → 2장은 train, 1장은 valid에 들어감
                    → 모델은 "병"이 아니라 "환자 A의 뼈 모양"을 외워서 맞힘
                    → CV 점수는 높은데 새 환자에게는 안 통함
```

위처럼 비슷한 경우가 생각보다 많은데
- 의료 데이터에서 한 환자의 여러 촬영본
- 한 사용자의 여러 로그 리뷰
- 한 원본 이미지에서 잘라낸 여러 패치, 같은 장면을 연속 촬영한 프레임
- 같은 상품의 여러 사진

실제로 모델이 만날 상황이 **처음 보는 환자라면 검증도 처음 보는 환자로 해야한다.** 그래서 환자 id를 group으로 주고 GroupKFold로 쓴다

### TimeSeriesSplit: 미래로 과거를 맞히지 않기

시간 순서가 있는 데이터를 섞어서 나누면 모델이 내일 데이터를 보고 어제를 맞히는 샘이 된다.

```
fold 0:  [ T ][ V ]
fold 1:  [ T ][ T ][ V ]
fold 2:  [ T ][ T ][ T ][ V ]
fold 3:  [ T ][ T ][ T ][ T ][ V ]

→ 항상 과거로 학습하고 바로 다음 구간으로 검증
```

모든 샘플이 검증에 쓰이지 않으므로 완전한 OOF가 생기지 않는다는 점은 알아둬야한다.

### fold는 파일로 고정해두기

fold 분할은 실험마다 새로 만들지 말고 **한 번 만들어서 저장해두고 모든 모델이 같이 쓰는것이 좋다. 나중에 stacking을 하려면 모든 모델의 OOF가 같은 분할에서 나와야하기 때문이다.**

```py
import pandas as pd
from sklearn.model_selection import StratifiedGroupKFold

df = pd.read_csv("train.csv").reset_index(drop=True)
df["fold"] = -1

sgkf = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)
for fold, (_, val_idx) in enumerate(sgkf.split(df, df["label"], groups=df["patient_id"])):
    df.loc[val_idx, "fold"] = fold

df.to_csv("train_folds.csv", index=False)
```

이후 모든 학습 스크립트는 `train_folds.csv`의 `fold` 컬럼만 보고 나누면 된다.

<br>

## 누수(leakage): CV 점수가 거짓말을 하는 경우

> 검증 fold의 정보가 조금이라도 학습쪽으로 넘어가면 CV점수는 실제보다 좋게 나온다 그리고 그 사실을 점수만 봐서는 알 수 없다.

### 랜덤 라벨인데 정확도가 0.91인 경우

샘플 100개, 피처 10,000개 짜리 완전한 난수 데이터에 라벨도 무작위로 붙였다 치자 이론상 어떤 모델도 0.5 이상을 낼 수 없다

```py
import numpy as np
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score, StratifiedKFold
from sklearn.pipeline import make_pipeline

rng = np.random.RandomState(0)
X = rng.randn(100, 10000)
y = rng.randint(0, 2, 100)          # 완전히 랜덤한 라벨
cv = StratifiedKFold(5, shuffle=True, random_state=42)

# 잘못된 방법: 전체 데이터로 피처를 먼저 고르고 CV
X_sel = SelectKBest(f_classif, k=20).fit_transform(X, y)
cross_val_score(LogisticRegression(max_iter=1000), X_sel, y, cv=cv).mean()
# → 0.91

# 올바른 방법: 피처 선택까지 fold 안에서
pipe = make_pipeline(SelectKBest(f_classif, k=20), LogisticRegression(max_iter=1000))
cross_val_score(pipe, X, y, cv=cv).mean()
# → 0.51
```

잘못된 방법에서는 피처를 고를때 검증 fold의 라벨까지 보고 우연히 라벨과 상관이 높아보이는 피처를 골랐기 때문에 검증 fold에서도 그 우연히 그대로 재현된 것이다

### 자주 나오는 누수 유형

- **전처리를 전체 데이터로 fit** 스케일러, PCA, 결측치 대체, 피처 선택, target encoding 등, 라벨을 쓰는 전처리 (피처 선택, target encoding)일수록 피해가 크다 -> `Pipeline` 으로 묶어서 fold안에서 fit되게 한다.
- **같은 출처의 샘플이 train/valid에 갈라짐:** GroupKFold 문제 아까 위에서 본 것이다 증강본을 미리 만들어 데이터셋에 넣어두고 나누는 경우도 해당한다 증강은 fold를 나눈뒤 train쪽에만 적용해야한다.
- **중복 샘플:** 같은 이미지가 파일명만 다르게 두 번 들어가 있는 경우 해시나 임베딩 유사도로 중복을 먼저 찾아 같은 group으로 묶어 두는게 좋다
- **시간 누수:** 미래 시점에만 알 수 있는 피처(예: 최종 처리 결과)가 입력에 들어가있는 경우


### 조용한 누수: 검증 fold에 과적합

- 검증 fold로 early stopping, best checkpoint를 고르면 그 fold점수는 약간 낙관적으로 나온다
- 같은 CV 점수를 보면서 하이퍼파라미터를 수백 번 바꾸면 결국 그 5개 fold에 잘 맞는 설정을 찾게된다

해결책은 두 가지로

1. **최종 확인용 hold-out을 따로 떼어 두기:** CV로 실험하고 정말 마지막에만 hold-out을 한 번 본다. 이 숫자는 튜닝에 쓰지 않는다.
2. **nested CV:** 바깥 CV는 평가용 안쪽 CV는 튜닝용 이중으로 돌린다 정확하지만 비용이 K² 배라 딥러닝에서는 잘 안 쓴다.

<br>

## 딥러닝 모델로 K-Fold 굽기

> 핵심: 모델을 k개 굽는것이라 비용이 k배가 된다 그래서 실험 단계와 최종 단계를 나눠서 굽는다.

### 기본루프 

```py
import numpy as np

df = pd.read_csv("train_folds.csv")
oof = np.zeros(len(df))
test_pred = np.zeros(len(test_df))

for fold in range(5):
    tr = df[df.fold != fold]
    va = df[df.fold == fold]

    model = train(tr, va, seed=42)          # va는 early stopping / best ckpt 선택용
    save(model, f"ckpt/exp012_fold{fold}.pt")

    oof[va.index] = predict(model, va)      # OOF 채우기
    test_pred += predict(model, test_df) / 5  # test는 5개 모델 평균

np.save("oof/exp012.npy", oof)
np.save("pred/exp012_test.npy", test_pred)
print("CV:", metric(df.label, oof))
```

여기서 저장하는 세 가지가 나중에 앙상블의 재료가 된다

- `ckpt/exp012_fod*.pt`: fold별 모델
- `oof/exp012.npy`: train 전체에 대한 정직한 에측
- `pred/exp012_test.npy`: test 예측 (5개 모델 평균)

실험 번호별 OOF와 test 예측을 반드시 저장해둬라. 앙상블은 결국 이 파일들을 조합하는 작업이다.

### 시간 아끼는 요령

모델 하나 학습에 2시간이면 5-fold는 10시간이다. 아이디어 하나 확인하는데 10시간을 쓰기는 부담스럽다.

- **실험 단계에서는 fold 0 하나만 돌린다.** 대신 fold 점수와 5-fold 평균이 같은 방향으로 움직이는지 몇 번 확인해둔다 방향이 맞으면 fold 0을 대리 지표로 쓴다.
- **해상도, epoch를 줄인 가벼운 설정으로 빠르게 비교하고**, 살아남은 설정만 full 해상도로 굽는다.
- **최종 후보만 5-fold 전체를 돌린다.**

### 최종 모델은 어떻게 만들까

K-Fold가 끝나면 모델이 k개 남는다 제출이나 배포용 모델을 만드는 방법은 두 가지다

| 방법 | 방법 | 장점 | 단점 |
|---|---|---|---|
| K개 모델 평균 | fold 모델 K개의 예측을 평균 | 추가 학습 없음. 자연스럽게 앙상블 효과 | 추론 비용 K배 |
| 전체 데이터 재학습 | 100% 데이터로 한 번 더 학습 | 추론 비용 1배. 데이터를 다 씀 | 검증셋이 없어 early stopping 불가 → epoch를 미리 정해야 함 |

전체 재학습을할때 fold별 best epoch의 평균을 참고한다. 데이터의 80퍼센트가 100퍼센트로 늘었으니 조금더 길게 경험적으로 1.1~1.2배정도 잡는 경우가 많지만 이건 정답이 아니라 경헙칙이니 데이터에 따라 확인이 필요하다.

대회에서는 보통 k개 평균을 쓰고, 서비스에서 추론 비용이 중요하면 전체 재학습이나 distillation (k개의 앙상블을 선생님으로 두고 작은 모델 하나를 학습한다)을 쓴다.

<br>

## 앙상블에서 효과가 있는 이유

> 서로 다르게 틀리는 모델들은 합치면 오차가 상쇄된다 핵심은 모델 개수가 아니라 얼마나 다르게 틀리는가 이다

### 비유: 항아리 속 콩 개수 맞추기

사람들에게 항아리 속 콩 개수를 각자 짐작하게 하면 개개인은 많이 틀리지만, 평균은 놀라울만큼정답에 가까워진다 그런데 누구는 많게 누구는 적게 틀리니 서로 상쇄된다.

그런데 모두가 같은 잘못된 힌트를 들었다면 다 같이 같은 방향으로 틀리고 평균을 내도 나아지지 않는다 앙상블도 마찬가지다

### 상관이 이득을 결정하는 관계

모델 n개가 각각 오차분산 σ²를 갖고, 모델끼리 오차의 상관계수가 ρ일 때, 평균 낸 예측의 오차분산은 다음과 같다.

```
앙상블 오차 분산 = ρ × σ² + (1 - ρ) × σ² / N
```

σ² = 1, N = 5로 놓고 ρ만 바꿔보면 이렇다.

| 모델 간 상관 ρ | N = 5 | N = ∞ |
|---|---|---|
| 0.0 (완전히 독립) | 0.20 | 0.00 |
| 0.3 | 0.44 | 0.30 |
| 0.5 | 0.60 | 0.50 |
| 0.9 (seed만 바꾼 수준) | 0.92 | 0.90 |

- **N을 무한히 늘려도 오차는 ρσ² 아래로 내려가지 않는다.**: 모델 개수보다 상관을 낮추는게 훨씬 중요하다
- seed만 바꾼 모델 5개 (ρ ≈ 0.9)는 오차를 8% 정도밖에 못줄인다 반면 성격이 다른 모델 5개(ρ ≈ 0.3)는 56%를 줄인다.

#### 다수결도 마찬가지

정확도 70%인 분류기 3개가 서로 독립적으로 틀린다면 다수결이 맞을 확률은

```
3개 다 맞음      = 0.7³            = 0.343
2개만 맞음       = 3 × 0.7² × 0.3  = 0.441
─────────────────────────────────────────
다수결 정답 확률                    = 0.784
```

70%짜리 3개로 78.4%가 될 수 있다 하지만 셋이 항상 같이 틀리면 다수결도 그대로 70% 일 것이다

<br>

## 앙상블 방법들

> 단순 평균 -> 가중 평균 -> rank 평균 -> stacking 순으로 복잡해진다. 복잡할수록 OOF에 과적합할 위험도 커진다

| 방법 | 하는 일 | 장점 | 주의점 |
|---|---|---|---|
| 단순 평균 (soft voting) | 확률을 그냥 평균 | 가장 안정적. 과적합 위험 거의 없음 | 약한 모델도 똑같이 반영됨 |
| hard voting | 클래스 다수결 | 확률이 없는 모델도 섞을 수 있음 | 확신의 정도를 버림. 보통 soft가 더 좋음 |
| 가중 평균 | OOF로 가중치를 찾아 평균 | 좋은 모델을 더 반영 | 가중치를 OOF로 정하므로 그 OOF 점수는 낙관적 |
| rank 평균 | 예측을 순위로 바꾼 뒤 평균 | 모델마다 확률 스케일이 달라도 OK. AUC 같은 순위 지표에 강함 | 확률 값 자체가 필요할 땐 못 씀 |
| stacking | OOF 예측을 입력으로 메타 모델 학습 | 모델 간 관계까지 학습 | 반드시 OOF로만 학습해야 함. 과적합 쉬움 |

### 단순 평균부터 시작하기

```py
oof_ens  = (oof_a + oof_b + oof_c) / 3
test_ens = (test_a + test_b + test_c) / 3
print("ensemble CV:", metric(y, oof_ens))
```

생각보다 단순 평균을 이기기가 어려운데 더 복잡한 방법을 쓰기전에 기준선으로 먼저 계산해두자

### 가중 평균

OOF 위에서 점수가 가장 좋은 가중치를 찾는다.

```py
import numpy as np
from scipy.optimize import minimize
from sklearn.metrics import log_loss

oofs  = np.stack([oof_a, oof_b, oof_c], axis=1)    # shape (n_train, 3)
tests = np.stack([test_a, test_b, test_c], axis=1) # shape (n_test, 3)

def loss(w):
    w = np.abs(w) / np.abs(w).sum()   # 음수 방지 + 합 1로 정규화
    return log_loss(y, oofs @ w)

res = minimize(loss, x0=np.ones(3) / 3, method="Nelder-Mead")
w = np.abs(res.x) / np.abs(res.x).sum()
test_ens = tests @ w
```

가중치가 [0.98, 0.01, 0.01]처럼 한쪽으로 극단적으로 쏠리거나 fold마다 최적 가중치가 크게 달라지만 OOF에 과적합하고 있다는 신호다 이럴땐 단순히 단순 평균이 더 안전하다.

### rank 평균

모델 A는 확률이 0.4~0.6 사이로 조심스럽게 내고 모델 B는 0.01이나 0.99처럼 극단적으로 낸다면 그냥 평균을 내면 B가 결과를 지배한다. 순위를 바꾸면 두 모델이 같은 무게로 섞인다

예를들어 샘플 하나에 A가 0.55, B가 0.99를 줬다면 단순 평균은 0.77로, A의 판단은 거의 묻히고 B의 확신만 남지만 반대로 각 모델안에서 순위(상위 몇퍼센트인지)로 바꾸면 A에서 상위 10퍼, B에서 상위 5퍼 같은 척도로 비교되므로 어느 한쪽의 확률 스케일에 끌려가지 않는다.

확률을 내는 방식이 서로 다른 모델 (신경망과 GBDT, 보정을 한 모델과 안 한 모델 등)을 섞을 때 특히 유용하다.

```py
from scipy.stats import rankdata

preds = [test_a, test_b, test_c]
rank_avg = np.mean([rankdata(p) / len(p) for p in preds], axis=0)
```

결과는 0~1 사이의 순위 점수이므로  AUC처럼 순서만 보는 지표일떄 쓴다.

> AUC(Area Under the Curve) 곡선 아래 면적의 약자로 머신러닝이나 통계, 의학진단에서 이진 분류 모델이나 검사 도구의 성능을 평가하는 대표적인 지표로 보통 ROC 곡선 아래의 영역 넓이를 뜻하며 ROC-AUC or AUROC라고 부른다
>
> 0과 1의 사이의 값을 가지고 1.0에 가까울수록 우수. 0.5 는 동전 던지기처럼 무작위로추측하는 수준 0.5미만은 예측순위가 반대로 뒤집힌 상태다.

### stacking

여러 모델의 예측을 피처로 삼아 어떻게 섞을지를 메타모델이 학습하게 하는 방식이다.

```
1단계 (base 모델들, 각자 5-fold)
  모델 A → oof_a (n_train,)   test_a (n_test,)
  모델 B → oof_b (n_train,)   test_b (n_test,)
  모델 C → oof_c (n_train,)   test_c (n_test,)

2단계 (메타 모델)
  입력: [oof_a, oof_b, oof_c]   shape (n_train, 3)   라벨: y
  예측: [test_a, test_b, test_c] shape (n_test, 3)
```

**여기서 oof를 써야하는 이유가 k-fold와 앙상블이 이어지는 지점인데**, 만약 베이스모델이 자기가 학습한 데이터에 대한 예측(in-fold 예측)을 메타 모델에 넘기면, 그 예측은 정답을 거의 다 맞히고 있을것이고,. 메타 모델은 가장 과적합한 모델을 믿으면 된다고 잘못 배운다. OOF는 test예측과 같은 조건(처음보는데이터)에서 나온 예측이라 메타 모델이 올바르게 배울 수 있다.

```py
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import PredefinedSplit, cross_val_predict

def logit(p, eps=1e-6):
    p = np.clip(p, eps, 1 - eps)
    return np.log(p / (1 - p))

X_meta      = logit(oofs)
X_meta_test = logit(tests)

meta = LogisticRegression(C=1.0)

# 메타 모델도 base 모델과 "같은 fold"로 CV해서 점수 확인
cv = PredefinedSplit(df["fold"].values)
meta_oof = cross_val_predict(meta, X_meta, y, cv=cv, method="predict_proba")[:, 1]
print("stacking CV:", metric(y, meta_oof))

meta.fit(X_meta, y)
final = meta.predict_proba(X_meta_test)[:, 1]
```

메타모델쪽 팁

- **메타 모델은 단순하게 둔다:** 로지스틱 회귀나 릿지정도면 충분하다 입력이 몇 개 안되는데 GBDT 같은 복잡한 모델을 쓰면 OOF에 금방 과적합한다
- **확률을 Logit으로 바꿔서 넣으면** 선형 메타모델이 다루기 좋아진다
- **stacking CV가 단순 평균보다 확실히 좋을때만 쓴다** 차이가 fold 표준편차 안이라면 단순 평균을 쓰는게 낫다.

> **blending**은 stacking과 비슷하지만 OOF 대신 따로 떼어둔 hold-out 셋의 예측으로 메타 모델을 학습하는 방식이다. 구현은 쉽지만 메타 모델이 볼 수 있는 데이터가 줄어든다.

<be>

## 다양성 만들기

> 시드만 바꾼 모델 <  하이퍼파라미터가 다른 모델 < 입력,증강이 다른 모델 < 아키텍처 계열이 다른 모델순으로 상관이 낮아진다

### 다양성을 만드는 축

- **알고리즘 계열:** GBDT(LightGBM, XGBoost, CatBoost)와 신경망은 틀리는 방식이 꽤 다르다. 정형 데이터에서 가장 효과가 큰 조합이다.
- **백본**: 비전이라면 CNN 계열 (ConvNeXt, EfficientNet)과 ViT 계열은 보는 방식이 달라서 잘 섞인다.
- **입력:** 해상도, crop 방식, 사용하는 피처 집합, 텍스트라면 최대 길이나 토크나이저.
- **학습 방식:** loss 함수, 증강 강도, 사전학습 가중치 종류.

### OOF 상관 먼저 확인하기

굽기 전에는 모르지만 구운뒤에는 OOF로 바로 확인할 수 있는데

```py
import pandas as pd

oof_df = pd.DataFrame({"convnext": oof_a, "vit": oof_b, "effnet": oof_c, "lgbm": oof_d})
print(oof_df.corr().round(3))
```

```
           convnext    vit  effnet   lgbm
convnext      1.000  0.912   0.981  0.743
vit           0.912  1.000   0.905  0.738
effnet        0.981  0.905   1.000  0.751
lgbm          0.743  0.738   0.751  1.000
```

이런값이라면 convnext와 effnet은 0.98로 거의 같은 모델이라 둘 중 하나만 써도 되고 lbgm은 단독 점수가 조금 낮더라도 상관이 낮아서 앙상블에 넣을 가치가 크다

**단독 점수가 낮은 모델이 앙상블 점수를 올리는 경우가 꽤 있다.** 그래서 후보를 고를 땐 단독 CV가 아니라 넣었을때 앙상블 CV가 오르는지로 판단한다.

### Greedy로 고르기 (ensemble selection)

후보 모델이 많을때 쓰는 간단하고 강력한 방법이다.

```
1. 앙상블 = 빈 목록
2. 후보 중에서 "앙상블에 추가했을 때 OOF 점수가 가장 많이 오르는 모델"을 하나 추가
   (같은 모델을 여러 번 추가해도 됨 → 사실상 가중치가 됨)
3. 점수가 더 이상 오르지 않을 때까지 2를 반복
```

같은 모델을 중복으로 뽑을 수 있게 하면 가중 평균과 비슷한 효과가 나면서도, 가중치를 연속값으로 최적화하는것이 보다 과적합이 덜한 편이다.

<br>

## 주의점 정리

> CV를 믿을 수 있어야 앙상블도 믿을수있다. 그리고 앙상블을 고르는 과정 자체도 OOF에 과적합일 수 있다.

- **모든 모델이 같은 fold 분할을 써야한다.** 분할이 다르면 OOF끼리 비교도 stacking할수도 없다, fold파일을 하나로 고정하자
- **앙상블 가중치나 모델 선택을 OOF로 했다면 그 OOF 점수도 낙관적이다"** 후보를 수십개 놓고 골랐다면 더 그렇다 마지막 확인은 손대지 않은 hold-out으로 한다.
- **확률 보정(calibration)을 다시 확인한다:** 평균을 내면 확률이 0.5쪽으로 모이는 경향이 있다. 임계값을 정해서 쓰는 서비스라면 앙상블 후의 확률 분포로 임계값을 다시 잡아야한다.
- **추론 비용을 계산해둔다**: 모델 4종 x 5fold x TTA 4번이면 이미지 한장에 포워드 80번이라 대회에서도 괜찮아도 서비스에서는 distillation, 전체 재학습 단일 모델을 고려해야한다
- **CV와 실제 점수 상관을 계속 확인한다:** CV가 오르는데 리더보드나 실서비스 지표가 안따라온다면 모델이 아니라 분할방식 group, 시간, 분포차이부터 의심해보자.

### 한번에 보기

```
1. 분할 정하기
   - 실제 상황 흉내: 처음 보는 사람? 미래 시점? → Group / Time
   - train_folds.csv 로 고정

2. 기준 모델 하나로 CV 세팅 검증
   - fold별 점수, 평균 ± 표준편차 기록
   - CV와 hold-out(또는 리더보드)이 같이 움직이는지 확인

3. 실험 단계
   - fold 0 하나로 빠르게 비교
   - 실험마다 OOF / test 예측 저장

4. 최종 후보 5-fold 전체 굽기
   - ckpt, oof, test_pred 저장

5. 앙상블
   - OOF 상관 확인 → 다른 성격의 모델 위주로 후보 선정
   - 단순 평균 → 가중 평균 / greedy → stacking 순으로 시도
   - 단순 평균보다 fold 표준편차 이상 좋아질 때만 복잡한 방법 채택

6. 마지막 확인
   - 손대지 않은 hold-out 으로 한 번만 평가
   - 추론 비용과 확률 보정 확인
```
