# RY3 Diagnostics — December 12–15, 2026

By Ryan (KING_RY3) and Ren (WR3N). Measured numbers only, failures included.

## The two flags

1. **19.59 was adapter-only.** The champion score was measured on the LoRA
   adapter over `saidutta69/Qwen3-1.7B-heretic`, never on the merged,
   quantized GGUF actually run locally. Nobody claims 19.59 survived
   quantization until measured.
2. **Judge ceiling.** A 1.7B same-family judge scoring 97–98% cannot separate
   good from great at the top and may favor its own style.

Both flags were correct. This is the hunt that followed.

## Protocol

Locked 240 untouched forever. Prompts byte-identical to the locked eval set.
Generation: 200 tokens, temp 0.7, top-p 0.8, top-k 20, ChatML with
empty-think + `<|im_end|>`. Original judge: Qwen3-1.7B, five criteria 0–4,
strict JSON, parse failures excluded from means, never zeroed.

## Small-judge results (compare within this table only)

| Arm | Score /20 | Parse | Notes |
|---|---:|---|---|
| Base | 18.03 | 240/240 | historical |
| Adapter faithful v01 | 19.59 | 240/240 | historical coronation |
| Merged Q4_K_M GGUF | 16.45 | 240/240 | Dec 12. Completeness 3.862 → 2.892, correctness 3.971 → 3.392, relevance 3.962 → 3.388, instruction_following 3.950 → 3.583, reasoning_quality 3.842 → 3.200. 151/240 regressions vs base. Answers 13% shorter (239 vs 276 chars avg). |
| Merged Q8_0 GGUF | 17.69 | 240/240 | Dec 13. +1.24 over Q4; completeness/reasoning recovered most; still −0.34 below base. |
| Merged unquantized bf16 | 18.03 | 239/240 | Dec 14. Exactly base, −1.56 vs adapter before quantization. Per-criterion: correctness 3.682, relevance 3.707, completeness 3.335, instruction_following 3.803, reasoning_quality 3.502. |
| fp32 merge → fp16 | 17.91 | 238/240 | Dec 14–15. |

## Delta audit

bf16 erases 28.1827% of delta weights vs fp16 4.1659%. Relative delta error:
bf16 14.2560% vs fp16 1.8718%. Delta/base norm ratio 1.1070% over
1,409,286,144 target weights. Real loss — but preserving the delta in fp32
did not restore 19.59 (17.91 vs bf16 merged 18.03, within noise).
**Merge precision cleared.**

## Adapter vs merged A/B (Dec 15) — the kill shot

Greedy decoding, fp32, same session, 48-prompt subset (every 5th of locked
240). Adapter: r=16, alpha=32, scaling 2.0, targets q/k/v/o/gate/up/down.

**Exact output match: 48/48. Token agreement: 2192/2192 (100%).**

Merged == adapter. Same model. Merge, LoRA scaling, and precision are all
cleared. The 19.59-vs-~18 gap lives in the original adapter eval: harness,
temp-0.7 sampling draw, or judge variance.

## Big-judge results (compare within this table only)

Saved answers re-judged, one judge for all arms (Ryan's rule): 8B
`Orenguteng/Llama-3.1-8B-Lexi-Uncensored-V2`, 960 judgments, 0 parse fails.

| Arm | Score /20 |
|---|---:|
| Adapter (Dec 12) | 20.00 |
| fp32 merge | 19.63 |
| Merged bf16 | 19.57 |
| Q8_0 GGUF | 19.38 |
| Q4_K_M GGUF | 19.02 |

Order is sane, gaps small. Quantization cost on this judge: Q8 −0.19,
Q4 −0.55 vs merged. This judge runs generous/ceiling; do not blend with
small-judge numbers.

## Conclusions

1. The champion was never broken. The ruler was.
2. Honest champion score: ~18 (small judge) / ~19.6 merged (big judge).
3. Q8 is the local sweet spot on i5-1335U + 16GB DDR4; Q4 trades quality
   for speed.
4. Raising the score = better data/recipe, not merge fixes. Recipe must
   transfer to another model; goal is a small model that reads big.
5. Open: adapter rerun under exact original protocol (parked notebook);
   hard eval set (84 prompts drafted) to freeze before any larger run;
   one judge for all arms, permanently.

## Standing rules

Abliterated/heretic bases only. Never continue from a failed adapter.
Locked 240 locked. Defective datasets quarantined, never trained on.
Honest numbers, failures included.
