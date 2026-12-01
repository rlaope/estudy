# GLM-5.4: Predicting the Loop Transformer Architecture

GLM-5.4 is the flagship model unveiled by Z.ai on November 23, 2026.

The core of this model is to make it **think deeper by running the same layers one more time** without increasing parameters.

Until now, most methods for scaling LLMs involved "increasing parameters." This meant adding more layers, incorporating more experts, or increasing hidden size. GLM-5.4 takes a different approach.

It passes 28 layers of **GLM-5 base** twice with the same weights. The parameters loaded into memory remain the same, but the computational depth a single token goes through increases.

Z.ai claims that this method allows a 750B-scale model to achieve intelligence comparable to 2T-3T parameter models. However, the comparison methodology has not been disclosed.

| Term | Meaning |
|---|---|
| Loop Transformer | A structure that repeatedly passes a bundle of layers sharing the same weights. |
| loop / iteration / pass | Passing through a bundle of layers once. GLM-5.4 does this twice. |
| residual stream | The main channel where each layer "adds" its results. The `h` in `h = h + layer(h)`. |
| gate | A valve that determines how much an update is reflected, with a value between 0 and 1. |
| DSA (DeepSeek Sparse Attention) | A method where an indexer selects only the top-k important tokens and applies attention only to those tokens. |
| indexer | A lightweight module in DSA that selects "which tokens to look at." |
| MLA (Multi-head Latent Attention) | Attention that compresses and stores KV into small latent vectors. Significantly reduces KV cache size. |
| sliding window attention | A method that applies attention only to the most recent W tokens. KV cache size is fixed at W. |
| iso-parameter | An experiment that compares models with the exact same number of parameters. |

<br>

## GLM 5.4

> What has been officially confirmed are 28 layers from GLM-5 base repeated twice, "per-token gate", "hybrid kv cache", and "1M Context". The total active parameters or MoE configuration have not yet been disclosed as of now.

| Item | Content | Source Level |
|---|---|---|
| Release Date | November 23, 2026 (for GLM Coding Plan subscribers) | [Official] |
| Architecture | Loop Transformer. 28 layers of GLM-5 base repeated twice. | [Official] |
| Scale | "750B scale" base. Total/active parameter count undisclosed. | [Official] Scale only |
| Claimed Performance | Comparable to 2T-3T parameter models. | [Official] Claim, comparison method undisclosed. |
| Context | 1M tokens, max output 128K. | [Official] |
| Input | Text, image, video, file (GLM-5.3 was text-only). | [Official] |
| Speed | Max 200 tok/s when idle, 70-80 tok/s at peak. | [Official] |
| API / Weights | API to be released after security evaluation, weights after safety work. Date TBD. | [Official] |
| MoE Configuration | Undisclosed. However, GLM-5 base is 744B total / 40B active MoE. | [Estimated] Likely inherited as is. |

### Evolution of GLM-5 Series

The GLM-5 series has evolved with a focus on maximizing base reuse and improving efficiency by only changing attention and computation methods. GLM5.4 is an extension of this trend.

| Version | Release | Key Changes |
|---|---|---|
| GLM-5 | 2026.02 | 744B total / 40B active MoE, 78 layers, MLA + DSA introduced. |
| GLM-5.1 | 2026.04 | Weight update (same architecture). |
| GLM-5.2 | 2026.06 | **IndexShare**: One DSA indexer shared by 4 neighboring layers. |
| GLM-5.3 | 2026.08 | GLM-5.2 base as is, performance improvement only through post-training. |
| GLM-5.3-Flash | 2026.08 | 320B / 18B active, linear attention (KDA) + MLA/DSA hybrid, multimodal. |
| **GLM-5.4** | **2026.11** | **GLM-5 bas |

Before understanding GLM-5.4, it's helpful to look at GLM-5.2's IndexShare.

DSA runs an indexer for each layer to select "2,048 tokens to look at this time." Based on GLM-5.1 settings, `index_topk=2048`.

However, measurements showed that the tokens selected by neighboring layers overlapped by 70-100%.

Therefore, GLM-5.2 ran the indexer in only one layer and allowed three other layers to use its selection results. For a 1M context, FLOPs per token were reduced by 2.9 times.

<br>

## What is a Loop Transformer?

> It's an architecture that passes a bundle of layers multiple times with the same weights, keeping parameters constant while increasing computational depth.

### Analogy: Entrusting a Manuscript to the Same Editor Twice

Hiring twice as many editors (increasing parameters) is costly. Instead, you can have the same editor review a manuscript once, and then review the revised version again. The person remains the same, but the revision happens twice.

In the first review, the main flow is established, and in the second review, parts missed in the first are refined. Even with the same person, the second review is meaningful because the input (manuscript state) has changed.

### Comparison with Standard Transformer

```
Standard Transformer (N layers)
  x → [L1] → [L2] → ... → [LN] → Output
  Parameters: N layers     Computational Depth: N

Loop Transformer (K layers, 2 passes)
  x → [L1 ... LK] → [L1 ... LK] → Output
       └ 1st Pass ┘     └ 2nd Pass ┘ (same weights)
  Parameters: K layers     Computational Depth: 2K
```

**Parameters occupy memory, and computational depth consumes FLOPs over time.**

The Loop Transformer chooses to become smarter by using more time, not more memory.

### Why This Direction?

LLM inference is mostly memory-bandwidth bound. Each time a token is generated, data must be read from HBM, while the GPU's computational units remain idle.

Running the layers one more time with the same weights means **reusing already-read weights**, which incurs much smaller additional cost than doubling the parameters. Doubling the layers would also double the weights that need to be read.

> To be precise, it's not entirely free, as weights might need to be re-read each time a layer is run. Z.ai states that they reduced memory overhead due to looping with fused kernels.

Loop Transformers are not a new idea:
- **Universal Transformer (2018)** first proposed a structure that repeatedly applies the same layers.
- **Recurrent depth research (around 2025)** saw experiments on latent reasoning in smaller models, where layers are repeated to "think" internally without generating tokens.
- **ByteDance Parallel Loop Transformer (2025.10)** shares the KV cache of the first loop with subsequent loops, and later loops augment only local information with gated sliding window attention.

GLM 5.4's KV cache design appears quite similar to the latter PLT, but Z.ai has not stated that they referenced PLT. This is my personal opinion.

GLM-5.4 is significant because **it's the first time this has been applied to a production flagship model of hundreds of billions of parameters.**

<br>

## Can't We Just Run Trained Layers Twice?

> A trained layer bundle is designed to be passed through once. If the output is fed back as input, the distribution shifts, and if residuals accumulate twice, activation values increase.

### Analogy: Stacking Stairs Designed for One Floor

Imagine a building where each floor (1st, 2nd, 3rd) has stairs of different heights.

Now, imagine taking stairs designed to go from the 1st to the 2nd floor and attaching an identical set on top of the 2nd floor. The stairs themselves are fine, but because they were designed for the 1st-floor height, starting from the 2nd-floor level might cause misalignment from the very first step.

### Problems

1.  **Different Input Distribution:** Layer 1 has only ever seen hidden states immediately after embedding during training. However, in the second pass, it receives hidden states that have already passed through all 28 layers. From Layer 1's perspective, this is an unfamiliar distribution.
2.  **Updates Accumulate Twice:** A transformer layer adds updates to the residual stream in the form of `h = h + Δ`, as shown below:

```
Assume a layer bundle increases h by approximately 1.5 times.

1st pass:  |h| = 1.0  →  1.5      (range seen during training)
2nd pass:  |h| = 1.5  →  2.25     (size never seen during training)

The next layer (rest of the stack) expects values around 1.5, but receives 2.25.
```

Actual values vary by model, but the general direction is that applying a size tuned for a single pass twice will lead to overflow. Release-related articles explain that natively looping this way causes activation values to explode.

Therefore, GLM-5.4 doesn't simply run the layers twice; it incorporates two mechanisms.

### Per-token Gate

> A separate gate for each loop determines "how much of this iteration's update to reflect" for each token. The first pass uses it cautiously, while the second pass uses it more extensively.

### Z.ai's Described Operation [Official]

-   Each loop has an independent per-token gate.
-   The gate writes candidate updates to the residual stream proportionally.
-   The gate value for the first pass is small, and the gate opens up in the second pass.
-   The gate also adjusts the step size based on token difficulty.

The exact formula has not been disclosed (as of now). Based on the description, the simplest form can be illustrated as:

```
Standard Layer:        h ← h + Δ(h)

GLM-5.4 (estimated):     h ← h + g_r(h) ⊙ Δ(h)

  r     = which loop number (1 or 2)
  g_r   = gate specific to loop r. Value 0-1 per token
  Δ(h)  = candidate update proposed by the layer bundle
  ⊙     = element-wise product
```

In terms of numbers:

```
Easy tokens ("the", closing parenthesis, etc.)
  1st pass: g = 0.2  → only 20% of update reflected
  2nd pass: g = 0.7  → 70% of update reflected

Difficult tokens (key values in formulas, variable names causing bugs, etc.)
  1st pass: g = 0.5  → larger step size
  2nd pass: g = 0.9
```

It's natural to view this as a way to use the first pass sparingly and prevent overflow from double accumulation (Problem 2). It's like distributing the updates across two passes so that their combined effect is similar to what a single pass would originally produce.

> Z.ai mentioned adaptive looping, where the number of loops varies per token, as a future task. In GLM5.4, all tokens go through exactly two passes, and only how strongly the gate reflects the update differs per token.

### Hybrid KV Cache and Index Reuse

> The second pass does not rebuild the KV cache from scratch. It reuses the sparse KV and attention indices selected by the first pass, and stores its own KV only for the recent sliding window.

#### Does looping double the KV cache?

Attention layers store the k and v of past tokens in the KV cache.

If 28 layers are run twice, a naive implementation would require **a separate KV cache for the second pass's 28 layers, spanning the entire context length.**

For a model using a 1M context, this is a significant problem.

### Z.ai's Solution [Official]

```
1st Pass (28 layers)
  - Select top-k tokens to look at using DSA indexer, as usual.
  - Store sparse KV for the entire context.

2nd Pass (same 28 layers)
  - Reuse the sparse KV selected by the 1st pass. ← Distant information
  - Reuse the attention indices from the 1st pass's indexer.
  - Store its own KV only within the recent sliding window. ← Close information
```

According to Z.ai, **the cost of adding one more loop is not the entire context cache, but rather the size of a single sliding window.**

Just as GLM5.2's IndexShare emerged from the observation that neighboring layers select nearly identical tokens, this also assumes that the first and second passes of the same layer will look at similar tokens.

### Estimated Savings

The KV cache of GLM-5 base (78 layers, MLA + DSA) is approximately 107.25 KiB per token in bf16. Divided by layer, this is:

```
KV per layer / token   = 107.25 KiB / 78 = 1.375 KiB
For 28 layers / token = 1.375 × 28     = 38.5 KiB
```

The additional memory per request is reduced from 38.5 GiB to 154 MiB, approximately 1/256th. In a serving environment that needs to handle multiple 1M context requests simultaneously, this difference determines whether looping can actually be used or not.

While the actual KV size per layer and window size for GLM 5.4 have not been disclosed, the order of magnitude difference is what matters more than the exact numbers.

<br>

## Training Method

Continued training, not from scratch.

> A pre-trained base was converted to a Loop Transformer architecture and then adapted with continued training. In a 30B experiment, training compute increased by only about 10 percent.

### Why Not Train from Scratch?

According to interpretations from release-related articles, models pre-trained from scratch with a loop architecture often lag behind standard models that use the same pre-training compute.

Z.ai took an already well-trained GLM-5 base, added the loop, and continued training from that state.

This approach is the same strategy GLM5.3 used, reusing the base and improving performance solely through post-training. **The direction is to perform expensive pre-training only once, and then iterate on architecture and training on top of it.**

### Validation by Scale

Z.ai stated that this architecture was validated across 1B, 4B, 30B, and 750B scales.

### 30B Iso-parameter Experiment

This is the result of comparing a loop version and a standard version using 30B models with identical parameter counts. The comparison was made after completing 200K long-context SFT in thinking mode, not 1M.

| Item | Result |
|---|---|
| Total Training Compute | Loop version used about 10% more. |
| Areas with Biggest Improvement | Math, scientific reasoning, long-context. |
| Average Output Length | 10-14% reduction in GPQA-Diamond, MMLU-Pro, etc. |

### Why Reduced Output Length is Interesting

Inference models typically use a long sequence of tokens to express thoughts and improve accuracy. However, the loop version achieved higher accuracy with shorter outputs.

One interpretation is that **some thoughts that would originally have been explicitly written out in tokens are now processed internally within the layers, specifically in the second loop.** This aligns with the latent reasoning direction of the recurrent depth research mentioned earlier.

From a practical perspective, solving the same problem with fewer output tokens reduces response latency and cost, partially offsetting the increased computation per token.

<br>

## Analyzing Inference Cost

> Memory (parameters and KV cache) remains almost the same, while computation per token increases. However, the reduced number of output tokens partially offsets this.

### How Much Does Computation Per Token Increase?

It has not been disclosed which 28 layers are looped, or how many layers the entire base has, according to GLM-5.4 standards.

Taking only the fact that GLM-5 base has 78 layers, let's calculate two scenarios.

```
Scenario A: 28 of 78 layers looped twice, remaining 50 layers once.
  Effective depth = 50 + 28 × 2 = 106 layers
  Layers per token computation = 106 / 78 ≈ 1.36x

Scenario B: The entire 28-layer bundle is the core of the model and is looped twice.
  Effective depth = 28 × 2 = 56 layers
  Layers per token computation = 2x (based on 28 layers)
```

Considering Z.ai's statement that it uses 28 layers of GLM-5 base and its 750B scale, scenario A, where a portion of the 78-layer base is repeated, seems more natural. However, this is not confirmed.

### Memory Aspect

```
Parameter memory     : No change (same weights reused)
KV cache           : 2nd pass adds only sliding window amount (small, as calculated above)
Weight read bandwidth  : Increases if weights are re-read each time layers are run
                     → Z.ai explained this is reduced with fused kernels.
```

Z.ai's disclosed speeds are 200 tok/s when idle and 70-80 tok/s at peak.

The weekly limit for GLM Coding Plan increased by 50% compared to GLM-5.3. The fact that the limit was increased despite increased computation per token suggests that the serving cost might be deemed manageable.

We'll know once the weights are released.

```
Low  ← low, light, minimal, none, thinking off
High ← medium, high
Max  ← xhigh, max, ultra, 또는 아무 값도 안 보냄
```
