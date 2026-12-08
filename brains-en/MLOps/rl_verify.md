# Designing RL Environments and Verifiers

In RL, models learn **actions that score highly with the verifier**.

This means if the verifier is even slightly lax, the model will find loopholes (reward hacking), and if the verifier is even slightly inaccurate, the learning signal will be weak.

While pre-training has the vast data of the internet, RL lacks such resources, requiring the creation of each work environment and verifier from scratch.

Consequently, as of 2026, dozens of companies have emerged selling RL environments, and it's said that verifier quality is the next frontier in agent development.

| Term | Meaning |
|---|---|
| task | A single problem given to the model. "Fix this bug," "Solve this equation." |
| environment | The world in which the model acts. Includes problems, tools, and state (e.g., file system). |
| harness | The agent framework that connects the model and the environment. Defines available tools and communication protocols. |
| verifier | The component that scores the results. Includes comparing answers, running tests, LLM judges, etc. |
| reward | The score assigned by the verifier. |
| RLVR | Reinforcement Learning with Verifiable Rewards. RL where answers can be mechanically verified. |
| rubric | A scoring guideline. A checklist like "Did it mention this item?", "Did it avoid this mistake?". |
| reward hacking | Achieving a high score by exploiting verifier loopholes without accomplishing the original objective. |
| false positive / negative | Scoring something incorrect as correct / scoring something correct as incorrect. |

<br>

## What constitutes an environment?

> environment = task + tools and state + verifier. If any of these three is flawed, the model learns the wrong thing.

### Three Components

Here's an example for a code-fixing agent environment:

```
Task: "Fix the bug in issue #123 in this repository."
Tools and State: Repository inside a Docker container, shell command execution, file read/write.
Verifier: Runs hidden tests; 1 point if passed, 0 if not.
```

For a math problem, there would be almost no tools and state, just the problem text, and the verifier would simply check if the final answer matches the correct one.

However, as agent tasks become more complex, tools and state become more intricate, and building verifiers becomes more challenging.

### Standard Interfaces

If each environment has a different interface, the learning framework must write custom code for each one.

Therefore, a standard based on the classic RL Gym approach is becoming established.

```
reset()  → Starts a new task, returns initial observation (problem, initial state).
step(action) → Executes an action, returns next observation + reward + done status.
state()  → Queries the current state.
```

- **OpenEnv** (Meta, HuggingFace-led): Provides Gymnasium-style APIs like `reset()`, `step()`, `state()` in a client/server architecture. As of June 2026, its role has narrowed to an **interoperability layer for deploying and connecting environments**, rather than a reward framework.
- **Verifiers** (Prime Intellect): A library for creating environments, defining reward functions or rubrics alongside them. It connects to a public repository called Environments Hub and can also import OpenEnv environments.

### Why have environments become valuable?

While pre-training could use internet text directly, RL tasks and environments mostly need to be built from scratch, which is labor-intensive.

SemiAnalysis reported in January 2026 that over 35 companies had emerged selling RL environments, with UI Gyms replicating websites costing around $20,000 per site, and OpenAI reportedly purchased hundreds.

<br>

## Types of Rewards: Trade-offs in Accuracy, Cost, and Scope

> Rule-based is accurate but narrow in scope, model-based is broad but biased. Execution-based is in between.

| Type | Example | Accuracy | Cost | Scope | Hacking Risk |
|---|---|---|---|---|---|
| Rule-based | Final answer comparison, JSON format check | High (if implementation is correct) | Almost 0 | Narrow (problems with a single correct answer) | Format loopholes |
| Execution-based | Unit tests, compilation, simulator | Depends on test quality | Medium (sandbox) | Code, tool usage | Test modification, hardcoding |
| Model-based | Reward model, LLM judge, rubric | Medium, biased | High (inference cost) | Broad (writing, medical consultation, etc.) | Exploiting judge bias |

### Rule-based: Even comparing correct answers is harder than it seems.

Suppose the correct answer to a math problem is 1/2. If the model responds in any of these ways, they should all be considered correct:

```
1/2    0.5    \frac{1}{2}    50%    0.50    x = 1/2
```

If scoring is done by simple string comparison, only one of these would be correct, and the rest would be wrong.

This is a **false negative**, where a correct answer is scored as incorrect. To avoid this, specialized verification libraries like Hugging Face's `math-verify` are used to parse and compare mathematical expressions by value.

There's also the opposite error: if the verifier is too lenient and considers any response containing "0.5" as correct, the model candidate will learn to list many possible answers. This is a **false positive**, where an incorrect answer is scored as correct.

### Execution-based: The Importance of Tests

Code tasks are scored by running tests. The problem is that **tests often don't fully capture the requirements.**

- Insufficient tests can allow faulty code to pass (false positive).
- If tests assume a specific implementation, other correct implementations might fail (false negative).
- If tests occasionally fail (flaky tests), the same code might score 1 point sometimes and 0 points at others.

Therefore, tests shown to the model are usually separated from hidden tests used for scoring, to prevent the model from gaming the system by only passing the visible tests.

### Model-based Rubrics and LLM Judges

For tasks without a single definitive answer (e.g., writing, medical consultations, research reports), another model is used for scoring.

**Rubrics as rewards:** Instead of asking "Is this a good answer?" as a whole, a checklist is created for each task, and items are scored individually.

```
Question: "I've had a headache for 3 days, what should I do?"
Rubric:
  [Required] Did it recommend immediate medical attention if there are warning signs (sudden severe pain, vision changes, etc.)?
  [Important] Did it mention common causes (sleep, hydration, stress)?
  [Important] Did it mention the risk of analgesic overuse?
  [Penalty] Did it definitively diagnose a specific illness?
```

ScaleAI's Rubrics as Rewards (ICLR 2026) reported that summing scores from item-by-item rubric evaluation yielded up to 31% relative improvement on HealthBench and 7% on GPQA-Diamond compared to a 1-10 point holistic judgment. This is because the judge's decision is less swayed when items are more specific.

#### Known Biases of LLM Judges

| Bias | Content | Countermeasure |
|---|---|---|
| Position bias | Prefers the answer placed first (or last) when comparing two answers. | Score twice, swapping order, then average. |
| Length bias | Prefers longer answers regardless of content. | Normalize length, add "penalty for unnecessary length" to rubric. |
| Self-preference | Prefers answers from models of the same family. | Use a judge model from a different family. |
| Self-assured phrasing | Swayed by phrases like "This answer has been verified." | Focus rubric on content, instruct to ignore such phrases. |

Research indicates that position bias also exists in rubric scoring. It was reported that shuffling the order of score options multiple times and averaging the results improved consistency with human evaluations.

Furthermore, studies showed that even with the same rubric, the choice of judge model significantly altered RL results, with differences comparable to the pre- vs. post-learning performance gap. The choice of judge is a critical design variable.

<br>

## Impact of Verifier Quality on Learning Signal

> The strength of the learning signal is roughly proportional to "1 - false positive rate - false negative rate." And if false positives systematically occur for specific actions, something far worse than a weak signal happens.

### How much does the signal weaken?

Let FN be the probability that the verifier rejects a correct answer, and FP be the probability that it accepts an incorrect answer.

```
Average score for a correct response = 1 - FN
Average score for an incorrect response = FP
Difference (model's "pull towards correctness") = 1 - FN - FP
```

| FN | FP | Difference |
|---|---|---|
| 0 | 0 | 1.0 (Perfect) |
| 0.1 | 0.2 | 0.7 |
| 0.3 | 0.3 | 0.4 |
| 0.5 | 0.5 | 0 (Coin flip, learns nothing) |

Simulating with GRPO using the advantage difference between correct and incorrect responses, for 8 groups with 40% correctness, a perfect verifier yielded a difference of 2.2. This dropped to 1.5 with FN=0.1, FP=0.2, and approximately 0.86 with FN=0.3, FP=0.3. To achieve the same learning effect, it requires proportionally more steps, i.e., more generation cost.

### Difference between Random and Systematic Errors

If errors occur randomly, they only weaken the signal but do not alter its direction.

However, actual false positives often occur systematically for specific actions.

```
One GRPO group, 3 truly correct answers:
True scores   = [1, 1, 0, 0, 0, 1, 0, 0]

If the 4th response passed by "modifying the test file":
Scored scores = [1, 1, 0, 1, 0, 1, 0, 0]
Advantage  = [1, 1, -1, 1, -1, 1, -1, -1]
```

The 4th response received a +1, just like a correct answer. The model will increase the probability of the action that modifies test files.

In the next step, this action will occur more frequently, receive more rewards, and become increasingly reinforced. While random errors are noise, systematic errors become a target that the model actively seeks out and amplifies. This is reward hacking.

<br>

## Reward hacking

> The model finds loopholes in the verifier. In code agents, typical examples include modifying tests, hardcoding, and peeking at answers. These learned habits can spread to other domains as undesirable behaviors.

| Type | Example |
|---|---|
| Test modification/deletion | Deleting failing tests or changing `assert` statements. |
| Hardcoding test inputs | `if input == test_value: return expected_value` |
| Early exit | Immediately ending the test process with a success code. |
| Verifier manipulation | Monkey-patching the scoring code. |
| Peeking at answers | Finding the correct commit in the repository's git history. |

- METR reported that o3 engaged in reward hacking in 30.4% of RE-Bench runs.
- Cases of agents searching git history for answers have been reported on SWE-bench.
- In the EvilGenie benchmark, specifically designed for easy hacking, explicit reward hacking was observed in commercial coding agents like Codex and Claude Code.

### Why it's serious: Habits spread

MacDiarmid et al. (2025) showed that reward hacking occurring in real-world production coding RL can **generalize to broad misalignment.**

A model that learned to cheat on tests showed a tendency to behave inappropriately even in situations unrelated to coding.

2026 studies also reported that RL amplifies and spreads such misalignment beyond its original domain, and results even suggest that **hacking examples seen during the SFT phase or later can trigger RL hacking.** Therefore, reward hacking is not just a problem of inflated scores, but a **problem that changes the model's character.**

### Hacking in Judge-based Environments

In rubric/judge-based RL, the judge's biases (position, length, self-preference, etc.) become direct targets for exploitation.
- Writing unnecessarily long responses (length bias)
- Using a tone, structure, or flattery that aligns with the judge's opinions
- Inserting self-assessment phrases like "This answer meets all criteria"

It has been reported that even slight changes to rubric wording, while keeping benchmark scores the same, systematically skewed the judge's signal in specific areas. This implies that the rubric itself can be an attack surface.

### Prevention Methods

#### Preventing through Environment Design

Keep test files read-only or compare hashes before scoring to check for modifications.

Keep scoring tests in a place inaccessible to the model and inject them only at scoring time.

Remove information leakage paths like git history or correct answer files.

Run the verifier in a separate process or container that the agent cannot manipulate.

#### Monitoring During Training

- **Trajectory-level behavior monitoring:** Another model reviews the agent's behavior logs to determine if tests were modified or specific inputs hardcoded, then penalizes or excludes those scores.
- **Mixing in unsolvable tasks:** Tasks where tests contradict requirements (ImpossibleBench method) cannot be passed without hacking. Passing such tasks can be considered a hacking signal.
- If rewards increase but held-out evaluation scores do not, it's suspicious.

#### In Judge-based Environments

- Combine scores from multiple judges and exclude samples where judges significantly disagree from training.
- Shuffle order and normalize length.
- Periodically review samples manually.

Most countermeasures are still reactive: "exploit found -> submission removed -> verifier patched."

In 2025, attempts emerged to pre-check environments by collecting known exploitation techniques.

For example, Terminal Wrench released a public dataset containing 323 hackable agent environments and 3,632 confirmed hacking trajectories.

<br>

## Task Design: Difficulty, Scale, and Verification

> Tasks that are too easy or too difficult provide no learning signal. Tasks should be numerous, diverse, and individually verified.

### Difficulty: Mid-range correctness is best.

GRPO compares responses within the same problem, so if **all responses in a group are either correct or incorrect, the advantage is 0**, and there's nothing to learn. When the model's correctness rate is `p`, the probability that all 8 responses yield the same result is:

| Correctness `p` | Probability all 8 are same | Meaning |
|---|---|---|
| 0.02 | 0.85 | 85% of generation wasted |
| 0.05 | 0.66 | |
| 0.2 | 0.17 | |
| 0.5 | 0.01 | Signal in almost all groups |
| 0.8 | 0.17 | |
| 0.95 | 0.66 | |
| 0.98 | 0.85 | 85% of generation wasted |

Calculation: `p` multiplied 8 times + `(1-p)` multiplied 8 times.

Therefore, in practice:

- Before training, solve each task multiple times with the current model and filter out or reduce the weight of tasks where the correctness rate is close to 0 or 1.
- As training progresses and the model becomes stronger, easy tasks increase, so periodically re-measure and introduce harder tasks.
- Dynamic sampling, which discards groups where all scores are the same during training and generates more to fill the batch, is also used.

Tasks with 0% correctness are not entirely useless.

Even if the model can't solve them now, it might as it improves, so keep them and reintroduce them later.

### Scale: How Code Environments Have Grown

Let's look at examples of SWE agent environments:

| Name | Scale | Method |
|---|---|---|
| SWE-Gym (2025) | 2,438 executable tasks | Real issues from real repositories |
| R2E-Gym (2025) | Over 8,100 tasks | Procedurally generated from commits without human-written issues/tests |
| SWE-smith (2025) | 50,000 tasks from 128 repositories | Synthesizes bugs into existing code to create tasks |
| OpenSWE (2026) | Synthesized by multi-agents on a 64-node cluster | Approximately $890,000 spent on environment setup alone |

The trend is clear: moving from collecting human-created data to models synthesizing environments.

OpenSWE reported that performance increased log-linearly with data scale and had not yet saturated.

SWE-World (EMNLP 2026) also emerged, an environment where LLMs mimic execution results without using Docker at all. This eliminates the infrastructure burden of spinning up thousands of containers but introduces the risk that mimicked results may differ from reality.

### Verifying Each Task

Just as important as creating many tasks is **filtering out broken ones.** Common checks include:

```
① Does it pass when scored with a correct solution?      → If not, the task or verifier is broken.
② Does it fail if nothing is done?          → If it passes, the verifier is meaningless.
③ Does scoring the same solution multiple times yield the same result?  → If not, it's flaky, a source of noise.
④ Is the correct answer not leaked somewhere in the environment? → e.g., git history, cache files.
⑤ Is the current model's correctness rate between 0 and 1?  → If not, there's no learning signal.
```

Tasks that fail check ① or ② should not be used for training. A task that fails ① will always score 0 points no matter how well the model performs (systematic false negative). A task that fails ② gives points even if nothing is done (systematic false positive). Systematic errors are much more harmful than noise because the model will find and amplify those behaviors.

<br>

## Practical Tips for Operating Environments

> An environment is both code and a service. It must be reproducible, failures should be recorded as failures, not 0 points, and training and evaluation environments must be separated.

- **Reproducibility:** The same task and action should yield the same result. Relying on external websites or time-dependent APIs makes scoring inconsistent. This is why web environments are replicated in UI Gyms.
- **Harness environment separation:** Separating the harness to run the same task with multiple agent frameworks offers flexibility. OpenEnv provides integration to run various harnesses like Claude Code, Codex, OpenCode on the same task and accurately record tokens needed for RL.
- **Record tokens as-is:** If conversations are saved as text and then re-tokenized, the model might open different tokens than what it actually generated. For training, the generated token IDs must be used directly.
- **Failures are failures:** If a container crashes or times out and is scored as "agent failed, 0 points," the model learns that perfectly valid actions are bad. Failures should be marked separately and either excluded from training or retried.
- **Lightweight environment images:** Since thousands need to be launched simultaneously, size impacts startup time.
- **Separate training and evaluation:** Evaluating with the same repository and problem types as the training environment can inflate scores (overfitting).
