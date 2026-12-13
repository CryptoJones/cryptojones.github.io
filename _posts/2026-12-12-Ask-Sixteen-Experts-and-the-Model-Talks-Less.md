---
layout: post
title: "Ask Sixteen Experts and the Model Talks Less"
description: "On Qwen4-35B-A3B, using sixteen experts instead of eight and rescaling the router lifted a 210-task score from 68.6 percent to 74.8 percent and finished sooner."
keywords: "Qwen4, mixture of experts, SGLang, router, Watch Your Norms, expert count"
audio: /audio/posts/Ask-Sixteen-Experts-and-the-Model-Talks-Less.mp3
---

On 12 December 2026, [李先生](https://x.com/lxd87257936/status/2131695511816298567) posted a short Chinese note about Qwen4-35B-A3B. The note said a three-line change, with no retraining, raised the model's score and cut its run time. The numbers in that note come from a public SGLang write-up. The model normally wakes eight experts for each token. The test woke sixteen, then rescaled the router's weights with a formula from a paper about using fewer experts. On a fixed set of 210 tasks, the score went from 68.6 percent to 74.8 percent. The model also wrote about 18 percent fewer tokens, so the whole run finished about 12 percent sooner. The change is a short patch at inference time.

> A **mixture-of-experts** model, or MoE, is a language model split into many small networks called experts. A router scores them and turns on only a few for each token. A **token** is a chunk of text, often a word or part of a word.

Qwen4-35B-A3B has about 35 billion parameters and uses about 3 billion of them on each token. It holds 256 routed experts, picks 8, and also runs one shared expert on every token. The test used the NVFP4 copy of the weights, which stores those weights in a 4-bit number format. It ran in SGLang on one NVIDIA RTX PRO 6000 with 96 GB of memory, with CUDA graphs on and an 8-bit cache for the running context.

## The volume knob

The router turns its scores into probabilities with a softmax, so they all add up to 1 across the 256 experts. SGLang then stretches the chosen few so those chosen weights add up to 1 by themselves. That stretch is the whole trick, and the whole hazard.

> The **residual stream** is the running list of numbers that each layer reads and then adds to. Later layers expect that list to stay about the size it had in training.

If you keep only 4 experts and then stretch those 4 until they add up to 1, you pour the missing weight into the survivors. The expert block gets louder than the residual stream. Later layers were not trained for that volume.

If you keep 16 experts and stretch those 16 until they add up to 1, you do the opposite. The original 8 get quieter, because their share is now split with 8 more. Later layers were not trained for that volume either.

Benedikt Ebing and Goran Glavaš wrote the fix for the quiet-card case, where you turn experts off to save memory. Their paper, "Watch Your Norms," was accepted at EMNLP 2026. Equation 4 is one number per token. Call it alpha.

> **Alpha** is the sum of the router probabilities for the experts you kept, divided by the sum for the eight the model was trained to use.

You stretch the chosen weights so they sum to 1, then multiply by alpha. When you kept 8, alpha is 1, and nothing changes. When you kept 4, alpha is below 1, so you turn the volume back down. The missing experts stay missing. You do not gift their weight to the ones that remain.

The same multiply works in the other direction. When you kept 16, alpha is above 1. After the multiply, the original 8 have the same weights they would have had at the stock setting. The next 8 are added on top, each with a smaller weight. The shared expert is left alone.

```mermaid
flowchart TD
  token["One token arrives"] --> scores["Router scores all 256 experts"]
  scores --> keep["Keep the top r scores"]
  keep --> stretch["Stretch them so they sum to 1"]
  stretch --> scale["Multiply by alpha"]
  scale --> run["Run those r experts"]
  run --> add["Add that mix onto the residual stream"]
```

*The stretch is the step that changes the volume. Alpha puts the volume back. At the stock count of 8, alpha is 1 and the multiply does nothing.*

In code, the weights have already been stretched. The patch only multiplies the routed ones:

```python
probs = torch.softmax(router_logits.float(), dim=-1)
mass_r = probs.topk(r, dim=-1).values.sum(-1, keepdim=True)
mass_train = probs.topk(k_train, dim=-1).values.sum(-1, keepdim=True)
out.topk_weights[:, :r].mul_(mass_r / mass_train)
```

The real hook is a few lines longer. It guards the divide and leaves any shared-expert column past column `r` untouched. The [reference hook](https://github.com/automagik-si/alexandria/blob/dev/tools/worker-images/sglang_norm_topk_hook.py) is Apache-2.0. A [pull request](https://github.com/sgl-project/sglang/pull/57197) would add an opt-in SGLang flag for the same idea. That pull request was still open when this was written. The numbers below come from the hook, not from a released flag.

## What the paper actually measured

The paper did not test Qwen4. It did not test raising the expert count. It tested turning experts down on three other models, Qwen3-30B-A3B, Qwen3.5-35B-A3B, and Gemma4-26B-A4B, across 100 languages and five tasks. All three were trained to use 8 experts.

On Qwen3.5, keeping 4 experts held 92.2 percent of the full 8-expert score when the weights were only stretched. Token alpha brought that to 98.2 percent. Keeping 2 experts held 47.0 percent. Token alpha brought that to 90.2 percent. Those figures are "how much of this model's own score survived," averaged over many languages. They are not the 210-task scores later in this post.

The paper's claim is about volume. Stretching a smaller set makes the expert block too loud next to the residual stream. Languages the model saw less of in training have a quieter residual stream, so they get hurt more. Alpha is a way to undo that, with no extra training and almost no extra time.

## The Qwen4 run

The SGLang issue runs the same formula on Qwen4, in both directions, on one locked battery of 210 items. The mix is AIME 2025 (30 math problems), GSM8K (60 grade-school word problems), a 40-task coding set labeled Polyglot Code, 40 Brazilian Portuguese items, and 40 tool-call items that have to return JSON. "High" and "extra-high" are the model's own effort settings. Extra-high is the setting the model card calls `xhigh`. It asks the model to think longer.

The author ran the stock 8-expert setting twice at high effort. The two runs do not match. Treat the gap between them as noise in this battery.

| Setup | Solved, of 210 | Mean tokens | Seconds |
|---|---:|---:|---:|
| 8 experts, high, run 1 | 144 | 1,029 | 843 |
| 8 experts, high, run 2 | 139 | 984 | 811 |
| 16 experts, high, no scale | 150 | 909 | 793 |
| 16 experts, high, with alpha | 157 | 847 | 743 |
| 8 experts, extra-high | 142 | 1,728 | 1,432 |
| 16 experts, extra-high, no scale | 155 | 1,438 | 1,253 |
| 16 experts, extra-high, with alpha | 161 | 1,311 | 1,172 |
| 4 experts, high, no scale | 107 | 1,369 | 1,085 |
| 4 experts, high, with alpha | 135 | 1,250 | 1,014 |

Read the high-effort block from the better stock run. Stock solved 144. Sixteen experts with no scale solved 150. Sixteen experts with alpha solved 157. That is the 68.6 percent to 74.8 percent in the opening. Tokens fell from 1,029 to 847, about 18 percent. Clock time fell from 843 seconds to 743 seconds, about 12 percent.

Sixteen experts at high effort also beat stock extra-high effort. Stock extra-high solved 142 and wrote 1,728 tokens. Sixteen with alpha, still at high effort, solved 157 and wrote 847 tokens. That is about half the tokens, and 743 seconds against 1,432.

A single hand-tuned scale did not do this job. At high effort, sixteen experts with one global multiplier of 1.15 solved 149. That is a hair under sixteen experts with no scale at all.

## Each step got slower. The run got shorter.

Waking twice as many experts does more work per token. A separate speed test forced the model to keep writing, so a shorter answer could not fake a faster run. Per step, sixteen experts cost 5.4 percent more time at batch size 1 (9.752 ms to 10.280 ms), 2.2 percent more at batch size 8, and 0.8 percent more at batch size 32.

The 210-task clock still fell, because the model wrote fewer tokens. The issue reports those as fewer thinking tokens. The test does not show the text of that thinking, so the honest claim stops at the count. Fewer tokens, times a step that is only a little slower, comes out as less wall time.

On the better high-effort stock run, the clock time per solved item fell from 843/144 seconds to 743/157 seconds. That is about 19 percent less time per solved item. It is arithmetic on this table. It is not a separate price study.

## Where the slices do not move together

The average went up. Some slices did not, and some of the pretty numbers in circulation are one cell of this table.

At extra-high effort, the coding set went from 30 percent to 55 percent with alpha, which is 12 of 40 tasks to 22 of 40. At high effort it only went from 37.5 percent to 42.5 percent, and the second stock run scored 22.5 percent on that same set. Forty tasks is a small sample. The doubling is one cell, not the whole result.

Brazilian Portuguese, also 40 items, moved more cleanly at high effort: 67.5 percent stock, 75 percent with sixteen experts and no scale, 85 percent with alpha. That rhymes with the paper's point about language and volume. It is one language on one battery, not the paper's 100-language study.

The math set argues with itself. At high effort, AIME 2025 was 43.3 percent stock, 40.0 percent with sixteen experts and no scale, and 50.0 percent with alpha. At extra-high effort it was 53.3 percent stock, 66.7 percent with sixteen experts and no scale, and 56.7 percent once alpha was added. On that extra-high math slice, the extra experts alone beat the extra experts plus the scale. Alpha still beat stock.

Tool-call JSON was already strong at eight experts, about 80 to 82.5 percent at high effort. Sixteen experts did not raise it. The rescue is the four-expert row. With no scale, tool-call JSON fell to 32.5 percent and the whole battery fell to 107 of 210. Alpha brought tool-call JSON back to 75 percent and the battery to 135 of 210. That is still below the stock 144, and the run took 1,014 seconds against the stock 843. On a card that already holds the weights, four experts was the worse deal in this test. The four-expert numbers were measured on the same 96 GB card. They are the relevant row if you are turning experts down to save bandwidth. They are not a published run on a small card.

GSM8K sat in the mid-90s in almost every row. There was little room left to move.

## What to take from it

Both pieces matter on this battery. Sixteen experts with no scale already beat stock. Alpha added another step, and it is the version that cut the tokens the most. The paper supplies the reason the scale exists. This issue is the evidence that the same ratio still helps when you turn the expert count up, on this model, on this day, on this list of 210 tasks.

It is one quantized checkpoint, one GPU, and one private battery. The stock score moved between two runs. A merged SGLang flag would make the recipe easier to repeat. Until that lands, the result lives in the issue and the hook.

## Sources

- 李先生 (@lxd87257936), [original Chinese post](https://x.com/lxd87257936/status/2131695511816298567), 12 December 2026.
- namastex888, [SGLang issue 57122](https://github.com/sgl-project/sglang/issues/57122), 10 December 2026. The 210-task table, the step times, and the hook.
- CarrotSwordsman, [SGLang pull request 57197](https://github.com/sgl-project/sglang/pull/57197), opened 11 December 2026. Opt-in flag, still open.
- Benedikt Ebing and Goran Glavaš, [Watch Your Norms: On Test-Time Expert Reduction in Multilingual MoEs](https://arxiv.org/abs/2612.13386), arXiv:2612.13386, 8 December 2026. Accepted to EMNLP 2026. Equation 4 is the per-token scale.
- SGLang cookbook, [Qwen4-35B-A3B](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B). 256 routed experts, 8 active, plus a shared expert.
- Qwen, [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B). Effort settings, including `high` and `xhigh`.
