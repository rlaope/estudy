# Ergo

What kind of model is Ergo?
- It is **Amazon's first open-weight frontier model**, unveiled at AWS re:Invent on December 1, 2026. It was developed by Amazon Frontier Model Research (FMR).
- Its purpose is **software engineering and long-running agent tasks**. It only handles text and cannot read images.
- It always performs reasoning. There's no on/off mode, so it uses more output tokens even for simple questions.
- The license is free, and commercial use and fine-tuning redistribution are permitted under policy compliance conditions.
- On Amazon Bedrock, it costs $1 per million input tokens and $3 per million output tokens, and was reportedly served at 400 tok/s on Trainium3.

| Item | Value |
|---|---|
| Total Parameters | ~1.1T (vLLM aggregated 1,105.6B) |
| Active Parameters per Token | ~55B (5% of total) |
| Number of Layers | 64 (layer 0 is dense, 1-63 are MoE) |
| hidden size | 8,192 |
| attention | GQA, 64 query heads, 8 KV heads, head dim 128, QK-norm |
| attention 배치 | 3:1 — sliding window (512 tokens, RoPE) 48 layers + global (NoPE) 16 layers |
| MoE | 8 selected from 256 routed experts + 1 shared expert |
| expert structure | non-gated ReLU², RMSNorm per expert output |
| router | sigmoid top-k, DeepSeek-style load balancing, routed scaling 2.83 |
| residual | FP32 residual stream, mixing with learnable channel-wise gates, sandwich norm |
| vocabulary | 262,144 |
| context | 1,048,576 tokens (including max 131,072 output) |
| 배포 정밀도 | MXFP4 (626 GB, default), MXFP8 (1.17 TB), BF16 (2.22 TB) |
| speculative decoding | Separately released 5-layer DSpark draft |

1.  **The sliding window is very short at 512 tokens.** Instead, a global layer that sees the entire context is placed every 4 layers.
2.  **Global layers have a NoPE structure with no positional encoding at all, and positional information is handled by RoPE in local layers.**
3.  **The expert uses ReLU² instead of SwiGLU.** This reduces the number of matrices from 3 to 2.
4.  **RMSNorm is applied to each expert output.** This is an unusual choice and affects the serving kernel design.
5.  **The residual stream is kept in FP32, and learnable gates are used for mixing.** This mechanism ensures the value magnitude remains stable even when stacking 64 layers.

## Overall Architecture

> 64 blocks are stacked, with each block following the order of attention -> FFN (MoE), and the type of attention changes every 4th block.

### Block Arrangement

```
레이어 번호:   0    1    2    3    4    5    6    7   ...  63
attention :  SWA  SWA  SWA  GLB  SWA  SWA  SWA  GLB  ...  GLB
FFN       :  Dense MoE  MoE  MoE  MoE  MoE  MoE  MoE  ...  MoE

SWA = 512토큰 sliding window attention (RoPE)
GLB = 전체 context global attention (NoPE)
```

Exactly which positions are global is determined by `global_attention_every_n_layers: 4` in the config. The diagram above shows a ratio of 1 global layer for every 4 layers; the actual indices should be checked in the implementation code.

### Computation Flow of a Single Block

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

A typical transformer simply adds `h = h + attention(norm(h))`. Ergo differs in that it **applies norm once more to the block output (sandwich norm) and learns the ratio when adding.**

### Parameters

Calculating directly from the config values yields the following.

| Component | Calculation | Parameters |
|---|---|---|
| routed expert | 63층 × 256개 × (8192×4096×2) | ~1,082B |
| attention | 64층 × ~151M | ~9.7B |
| shared expert | 63층 × (8192×8192×2) | ~8.5B |
| embedding + LM head | 262,144 × 8,192 × 2 | ~4.3B |
| 0번 dense FFN + router 등 | | ~0.7B |

98% of the total consists of routed experts, which is why in deployment checkpoints, only routed experts are reduced to mxfp4/mxfp8, while attention and shared experts are kept in bf16, and embedding and LM head in FP32.

The parameters actually used by a single token are 8 routed experts (approx. 33.8B) + shared expert (8.5B) + attention (9.7B) + LM head (2.1B) + others, totaling approximately 55B, as per official figures.

## Attention 1: 3:1 Sliding Window + Global

> A structure where 3 out of 4 layers only see the most recent 512 tokens, and 1 layer sees the entire context, designed to make only the 16 global layers handle the KV cache for long contexts.

### Sliding Window Attention (SWA)

Standard attention sees **all preceding tokens** for the current token. Sliding window attention only sees the preceding `w` tokens. For Ergo, `w = 512`.

```
토큰 위치:      ... 9,487  9,488  ...  9,999  [10,000]
global 층:     전부 봄 ───────────────────────────→
SWA 층:                      9,488 ~ 9,999만 봄 → (512개)
```

### Why This Design?

The KV cache stores the k and v values of tokens seen so far. The size per token per layer is as follows:

```
KV head 8개 × head dim 128 × (K와 V) 2 = 2,048개 숫자
BF16(2 byte)이면 4 KiB, FP8(1 byte)이면 2 KiB
```

If all 64 layers were global (BF16)

```
4 KiB × 64층 = 토큰당 256 KiB
1M 토큰이면 256 GiB   ← 요청 하나에 GPU 몇 장 분량
```

If only 16 layers are global, like in Ergo

```
global: 2 KiB × 16층 = 토큰당 32 KiB → 1M 토큰이면 32 GiB
SWA   : 512토큰까지만 저장하면 됨 → 길이와 무관하게 고정
        (FP8 기준 48층 × 512토큰 × 2 KiB ≈ 48 MiB)
```

Calculations by the sglang team are similar: for FP8 KV, global layers consume 32 KiB per token, totaling about 32 GiB for 1M tokens, compared to 128 GiB if all layers were global. SWA layers are fixed at 48 MiB per sequence. This effectively reduces the KV cache by a factor of four in long contexts.

### Window 512

This value is quite short. Comparing it with other models:

| 모델 | local:global | window |
|---|---|---|
| gpt-oss | 1:1 | 128 |
| **Ergo** | **3:1** | **512** |
| Gemma 3 | 5:1 | 1,024 |
| Cohere Command A | 3:1 | 4,096 |

While a shorter window makes SWA layers cheaper, all information from distant contexts is transmitted solely through global layers.

Ergo's design strongly separates roles: local layers handle only very close contexts, while global layers handle distant contexts.

### How Does It Differ from Linear Attention Hybrids?

Models like Qwen3.5 and Kimi Linear from the same period use 3 layers of linear attention + 1 layer of full attention. Although the apparent ratio is 3:1, their characteristics differ.

| | Ergo (SWA + global) | linear attention 하이브리드 |
|---|---|---|
| Range remembered by cheaper layers | Only the most recent 512 tokens, precisely | All from the beginning, compressed |
| Memory of cheaper layers | 512 tokens' worth of KV (fixed) | Fixed-size state matrix |
| Kernel/Infrastructure | Existing attention kernel as is | Dedicated kernel required |
| Prefix caching, speculative decoding rollback | Same as standard attention, easy | Tricky due to state |

Criticism has also emerged on Hacker News and elsewhere, stating that it's "not true sparse/linear attention but SWA + dense global, leading to high KV burden in long contexts." Conversely, a benefit is that it uses only proven attention mechanisms, simplifying the serving infrastructure. Indeed, sglang reported prefix cache hit rates in the 99th percentile.

## Attention 2: Global Layers Use NoPE, Local Layers Use RoPE

> Positional information is handled by local layers that observe nearby distances, while global layers search based solely on content, without positional signals.

### RoPE and NoPE

-   **RoPE:** Rotates q and k based on position, making the dot product of two tokens affected by their distance.
-   **NoPE (No Positional Encoding):** Does not include positional encoding at all. The model can indirectly infer position due to the causal mask (only looking forward).

### Reasons for Omitting Positional Information in Global Layers

RoPE tends to show unstable performance at positions longer than those seen during training, because the rotation angle extends into an unseen range. If RoPE were used in global layers when targeting a 1M context, this problem would arise directly.

Ergo separates the roles:

-   **Local (SWA layers):** Since they only see within 512 tokens, RoPE positions are always in the 0-511 range, avoiding extrapolation issues. Positional information like word order and local structure is handled here.
-   **Global (NoPE):** Focuses on finding tokens related to the content, regardless of their position, without positional signals. Since there's no positional encoding, issues like unseen angles don't arise even with longer contexts.

This combination is not new to Ergo; Cohere Command A (3:1 SWA RoPE + global NoPE) and Llama4 (iRoPE, with NoPE global layers every 4 layers) have used similar approaches.

Note that sglang documentation states that local layers use RoPE in the GPT-J style (rotating adjacent pairs of dimensions). When implementing directly or porting to another framework, be sure to verify the RoPE style (GPT-J interleaved / GPT-NeoX half-split). If incorrect, the output will be strange without errors.

### QK-Norm

In all layers, RMSNorm is applied to q and k for each head. This prevents the qk dot product from becoming too large, which would cause softmax to skew towards one side, thereby stabilizing training. Most recent models like OLMo2, Gemma 3, and Qwen3 use this.

### GQA

64 query heads share 8 KV heads. 8 query heads share one KV head, and fewer KV heads result in a smaller KV cache. If all 64 had separate KV heads, the KV cache from section 2.2 would have been 8 times larger.

## MoE: 8 out of 256 + 1 Shared

> For each token, a router selects 8 out of 256 experts, and one always-on shared expert is added. Experts have a ReLU² structure, and norm is applied to each expert's output.

### MoE Basics

Imagine a company with 256 experts. When a task comes in, a router (receptionist) selects the 8 most suitable experts, and one shared expert (general affairs) always works on common tasks. The company has many employees overall, but only 9 people work on any single task.

Thanks to this, although the model capacity is 1.1T, the per-token computation is at the level of a 55B model.

### Router: Sigmoid Top-K

1)  Calculate scores for each of the 256 experts using input x (8,192 dimensions)
2)  Apply sigmoid to scores → values between 0 and 1
3)  Select the top 8
4)  Renormalize the selected 8 scores so their sum is 1
5)  Multiply by a routed scaling factor of 2.83

-   **Sigmoid instead of softmax:** Each expert's score is independent. It's not a competitive structure where one expert's score rising causes another's to fall. This is the same method used by DeepSeek V3.
-   **DeepSeek-style load balancing:** The config specifies `moe_load_balance_strategy: "deepseek"`. This is a method (auxiliary-loss-free) that adjusts a bias per expert, used only during selection, to prevent tokens from concentrating on specific experts. It's the same method used in DeepSeek V3, balancing without adding a separate term to the loss function.
-   **Routed scaling 2.83:** The config value is 2.8284..., which is exactly 2√2. Since normalized weights sum to 1, the routed output can become smaller. This constant is multiplied to match the magnitude with the shared expert output. DeepSeek V3 uses 2.5.

### Expert Structure: Non-Gated ReLU²

Most modern LLMs use SwiGLU for FFNs, but Ergo uses **ReLU² (ReLU squared)**.

```
SwiGLU (Llama, Qwen, DeepSeek 등)
  out = ( SiLU(x W_gate) ⊙ (x W_up) ) W_down      ← 행렬 3개

ReLU² (Ergo)
  out = ( relu(x W_up) )² W_down                   ← 행렬 2개
```

-   **Number of matrices 3 -> 2:** Allows for a larger intermediate size with the same parameters and reduces memory.
-   **ReLU makes negative values zero:** This results in many zeros in intermediate activation values (sparsity), and squaring further amplifies large values.
-   Squared ReLU was proposed in the Primer (2021) research and used in NVIDIA Nemotron series, among others. Its use in a frontier-level MoE instead of SwiGLU is a notable choice.

The sizes are: routed expert intermediate 4,096, shared expert 8,192, and layer 0 dense layer 32,768.

### Per-Expert Output RMS Norm

This is a unique feature of Ergo: **RMSNorm (including a learnable scale) is applied to the output of each of the 8 selected experts**, followed by a weighted sum.

```
일반 MoE:  out = Σ w_i × expert_i(x)
Ergo    :  out = 2.83 × Σ w_i × RMSNorm_i( expert_i(x) )  +  shared(x)
```

Without official explanation, it's speculated that if each expert's output magnitude varies, larger experts might dominate the results. Applying norm to each output ensures that each expert's contribution is fairly mixed according to the router weights. This is also likely to aid training stability in a deep 64-layer model.

Regarding serving impact, standard MoE kernels often use optimizations that pre-multiply router weights `w_i` into expert computations. In Ergo, because the norm is in between, **weights cannot be inserted before the norm.** This is why vLLM and SGLang directly fused per-expert RMSNorm into their MoE kernels (MegaMoE) for Ergo.

### First Layer Only Dense

Layer 0 is a large dense FFN (intermediate 32,768) instead of MoE. It's known that for the bottom-most layer, which often performs common foundational processing for all tokens, passing everything through the same network without a router leads to more stable training. DeepSeek V3 also keeps the first few layers dense.

## Residual: FP32 Stream and Learnable Gates

> Block outputs are not simply added; they are mixed with a "new information ratio g, existing information ratio √(1-g²)." This mechanism prevents the value magnitude from increasing even after 64 layers.

### Problem with Standard Residual

A standard transformer simply adds the output of each block.

```
h = h + block(h)
```

After passing through 64 layers, it's added 64 times, so the magnitude (variance) of the residual stream's values can continuously increase with each layer.

Consequently, the block outputs of later layers become relatively smaller, reducing their influence, and rounding errors increase in low precision.

### Ergo Approach

According to vLLM's explanation, Ergo uses a learnable value `s` per channel and mixes them as follows:

```
g = sigmoid(s)                              (0~1 사이)
h ← g × post_norm(x) + √(1 - g²) × h
```

Why √(1 - g²): If the magnitudes (variances) of two values are both 1 and they are independent, the variance of the mixed result is

```
g² × 1 + (1 - g²) × 1 = 1
```

thus always remains 1. The residual magnitude stays constant regardless of the number of layers. How much new information is received is learned per channel.

In terms of numbers:

```
g = 0.6  →  √(1 - 0.36) = 0.8   → 새 정보 0.6, 기존 0.8 (0.36 + 0.64 = 1)
g = 0.28 →  √(1 - 0.0784) ≈ 0.96 → 새 정보는 조금만, 기존은 거의 유지
```

### FP32 Residual and Sandwich Norm

-   **FP32 residual stream:** Even if internal block computations are done in BF16/MXFP4, the residual values flowing between layers are carried in FP32. This means precision is not spared, even for values accumulated 64 times. Embedding and LM head are also in FP32.
-   **Sandwich norm:** Applies RMSNorm to both the block input (pre-norm) and output (post-norm). This method, used in Gemma 2/3 and others, ensures the block output size is consistent, allowing the mixing in 5.2 to work as intended.

Amazon reported 96% goodput during pre-training and, according to reports, experienced no loss spikes. It's worth noting that pre-expert norm, sandwich norm, variance-preserving residual, and QK-norm are all choices aimed at **stably training deep and large models**.

## Other Components

### 262K Vocabulary

The vocabulary size is 262,144, the same as Gemma 3. A larger vocabulary can represent the same sentence with fewer tokens, but it increases the LM head size (262,144 x 8,192 ≈ 2.1B parameters). For serving, 260,000 logits must be computed and sampled per token, which increases the burden when validating multiple tokens simultaneously with speculative decoding. This is why vLLM added a separate option, `--enable-batch-sharded-sampling`, to shard logits across multiple GPUs for sampling.

### DSpark Draft Model

Ergo also released a separate checkpoint (Amazon-FMR/Ergo-dspark, approx. 6.48 GB) for its speculative decoding draft model.

-   **Speculative decoding:** A small draft model predicts several next tokens, and the large model validates them all at once, accepting up to where they match. The resulting distribution is the same as if the large model ran alone.
-   **DSpark:** A method unveiled by DeepSeek in June 2026, which predicts multiple tokens block by block, aligns them with light sequential heads, and includes acceptance probabilities for each token to adjust validation length.
-   **Draft for Ergo:** A small 5-layer model that predicts 8 tokens at a time. It shares the target's embedding and LM head.

According to the model card, the following items have not been disclosed.

-   Number of pre-training tokens, data composition
-   Optimizer, learning rate schedule
-   Subsequent training methods (SFT, RL configurations, etc.)
-   Official ablation studies for architectural choices

## Serving

> Serving optimization can be summarized as treating SWA layers and global layers differently, and processing MoE in one go.

### Hardware Scale

The base checkpoint, with routed experts reduced to MXFP4, is 626GB. The validated configurations for vLLM are as follows:

| Hardware | Base Configuration | Parallelization |
|---|---|---|
| B300 | 8장 1노드 | TP8, EP8 |
| GB300 / GB200 | 2 tray (8 GPU) | DP2 × TP4, EP8 |
| H200 | 8장 1노드 (MXFP4) | DP2 × TP4, EP8 |

This is not a model that can be run on one or two local GPUs.

**Parallelization Terminology**

-   **TP (tensor parallel):** Splits a single matrix across multiple GPUs for computation.
-   **EP (expert parallel):** Distributes experts across multiple GPUs, sends tokens to the GPU where the corresponding expert resides, and then combines the dispatched results.
-   **DP attention:** Attention processes different requests per GPU group, while only MoE is processed by all together.

### Differentiating KV Cache by Layer Type

#### vLLM

-   Only the KV for the 16 global layers and 5 draft layers is reduced to FP8, while the 48 SWA layers remain in BF16. This increases KV capacity by 1.91 times with BF16-equivalent accuracy.
-   SWA layers only store 512 tokens, so they are inherently small, and there's less reason to reduce precision. Conversely, global layers grow proportionally with context length, so reducing them to FP8 has a significant effect.
-   `--draft-kv-pool`: Separates the draft's SWA KV into a dedicated block pool to eliminate padding waste that would occur if aligned with the target's global layer group.

#### SGLang

-   **Splits KV pool into two:** A full-length pool for the 16 global layers and a pool for the 48 SWA layers. The SWA pool immediately releases tokens pushed out of the window.
-   The prefix cache (Radix Cache) covers both pools, achieving hit rates in the 99th percentile for agent coding workloads (DeepSWE).
-   Using HiCache, which offloads KV to host memory, increased hit rates from 52.6% to 98.2% in a 64-session agent benchmark, and reduced step latency from 269 seconds to about 75 seconds.

### MoE Kernel MegaMoE

On Blackwell GPUs, MegaMoE is used to process a single MoE layer with one kernel execution. It fuses all of the following:

-   Sending and receiving tokens to/from the GPU where the expert resides (EP dispatch/combine)
-   MXFP4/MXFP8 routed expert computation
-   **Per-expert RMSNorm**
-   BF16 shared expert computation

With this kernel, sglang achieved 1,243 → 2,116 tokens/s under conditions of bs=32 and 135K context.
