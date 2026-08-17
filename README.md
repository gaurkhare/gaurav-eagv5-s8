# The Price of Attention

**EAG V5 · Session 8 assignment — every attention mechanism, in chronological launch order.**

A single-file web app (`index.html`, no build step, no dependencies beyond Google Fonts) that lays out nineteen attention mechanisms **in the order they were launched** — not the order they are taught, not grouped by family. Each entry answers four questions: *what problem existed at that moment*, *what the mechanism actually does*, *what it buys and what it gives up* (honest pros/cons), and *when you would pick it*.

- **Live:** https://gaurav-eagv5-s8.netlify.app
- **Repo:** https://github.com/gaurkhare/gaurav-eagv5-s8

## Why chronological order is the point

Vanilla attention was never wrong — it was expensive. Two bills: **compute** (T² pairwise scores) and **memory** (a KV cache that grows with every token, per user), plus the two problems that keep interrupting the payment plan: **position** and **length**. Read in date order, the field visibly oscillates between these bills — exactness (2017) → compute & memory (2019) → the split road (2020) → repair of what cost-cutting broke (2021) → the engineer's interruption (2022) → length-without-retraining (2023) → memory, smarter (2024) → sparsity in production (2025). Every card carries a color-coded **bill stamp** so the oscillation is visible at a glance; the hero ribbon plots it.

Three patterns only the timeline shows: **solutions precede their demand** (MQA 2019 was ignored until serving made its bill universal in 2023); **nothing is deleted, everything is recombined** (DSA 2025 = top-k 2019 + a cheap indexer, stacked on MLA 2024, which required partial RoPE 2021); and **the pendulum** — every payment on one bill exposes the other.

## Interactive widgets (5) + animated cards

1. **Standard attention playground** — six tokens, live QKᵀ softmax heatmap, sharpness slider, causal-mask toggle (turn it off and watch weight leak onto the future).
2. **The two bills** — one context slider driving both the T² score count and the T-proportional KV cache.
3. **Top-k catch** — a k-slider that shows values read falling while scores-computed-to-find-top-k stays fixed at 12/12: the proposal-cost catch that NSA/DSA exist to pay.
4. **RoPE dial** — two rotating vectors; drag *gap* and the score changes, drag *shift both* and it doesn't. Toggle RoPE off to see the dot product go distance-blind.
5. **KV-cache calculator** — MHA-32 / GQA-8 / GQA-2 / MQA / MLA arms, context and concurrent-user sliders, using the session's exact yardstick (48 layers, head_dim 128, bf16). At 32K × 8 users, GQA-8 reproduces the lesson's **51.54 GB** to the decimal (6.44 GB per user).

The remaining mechanisms get animated-static SVG/CSS diagrams (sliding-window sweep, sink-vs-evicted cache, add-only-vs-delta write, dense-vs-sparse pattern). `prefers-reduced-motion` is respected; keyboard focus is visible; layout is responsive to mobile.

## Dates & sources (the part that gets checked)

Rohan's warning taken literally: **every date below was verified against the primary source** during the build — the arXiv **v1 submission date** from each paper's own listing wherever a paper exists, and the release announcement where one doesn't. `dates.json` ships the same table machine-readable. A date that cannot be re-derived from a shipped artifact does not belong in the submission.

| # | Mechanism | Launch date | Date basis | Source |
|---|-----------|------------|------------|--------|
| 1 | Absolute learned positions | **8 May 2017** | arXiv v1 submission | [arXiv:1705.03122](https://arxiv.org/abs/1705.03122) — Gehring et al., *ConvS2S* |
| 2 | Scaled dot-product + sinusoidal | **12 Jun 2017** | arXiv v1 submission | [arXiv:1706.03762](https://arxiv.org/abs/1706.03762) — Vaswani et al. |
| 3 | Sparse / top-k attention | **23 Apr 2019** | arXiv v1 submission | [arXiv:1904.10509](https://arxiv.org/abs/1904.10509) — Child et al. |
| 4 | Multi-query attention (MQA) | **6 Nov 2019** | arXiv v1 submission | [arXiv:1911.02150](https://arxiv.org/abs/1911.02150) — Shazeer |
| 5 | Sliding-window attention | **10 Apr 2020** | arXiv v1 submission | [arXiv:2004.05150](https://arxiv.org/abs/2004.05150) — Beltagy et al., *Longformer* |
| 6 | Linear attention | **29 Jun 2020** | arXiv v1 submission | [arXiv:2006.16236](https://arxiv.org/abs/2006.16236) — Katharopoulos et al. |
| 7 | Delta rule (FWP) | **22 Feb 2021** | arXiv v1 submission | [arXiv:2102.11174](https://arxiv.org/abs/2102.11174) — Schlag, Irie & Schmidhuber |
| 8 | RoPE | **20 Apr 2021** | arXiv v1 submission | [arXiv:2104.09864](https://arxiv.org/abs/2104.09864) — Su et al., *RoFormer* |
| 9 | ALiBi | **27 Aug 2021** | arXiv v1 submission | [arXiv:2108.12409](https://arxiv.org/abs/2108.12409) — Press, Smith & Lewis |
| 10 | **FlashAttention** ★bonus | **27 May 2022** | arXiv v1 submission | [arXiv:2205.14135](https://arxiv.org/abs/2205.14135) — Dao et al. |
| 11 | Grouped-query attention (GQA) | **22 May 2023** | arXiv v1 submission | [arXiv:2305.13245](https://arxiv.org/abs/2305.13245) — Ainslie et al. |
| 12 | NTK-aware RoPE scaling | **Jun 2023** | Reddit post — no paper exists; month verified via the post and its formal citation as prior work in the YaRN paper | [r/LocalLLaMA · u/bloc97](https://www.reddit.com/r/LocalLLaMA/comments/14lz7j5/ntkaware_scaled_rope_allows_llama_models_to_have/) |
| 13 | YaRN | **31 Aug 2023** | arXiv v1 submission | [arXiv:2309.00071](https://arxiv.org/abs/2309.00071) — Peng et al. |
| 14 | Attention sinks (StreamingLLM) | **29 Sep 2023** | arXiv v1 submission | [arXiv:2309.17453](https://arxiv.org/abs/2309.17453) — Xiao et al. |
| 15 | Multi-head latent attention (MLA) | **7 May 2024** | arXiv v1 submission | [arXiv:2405.04434](https://arxiv.org/abs/2405.04434) — DeepSeek-AI, *DeepSeek-V2* |
| 16 | Gated DeltaNet | **9 Dec 2024** | arXiv v1 submission | [arXiv:2412.06464](https://arxiv.org/abs/2412.06464) — Yang, Kautz & Hatamizadeh |
| 17 | Native sparse attention (NSA) | **16 Feb 2025** | arXiv v1 submission | [arXiv:2502.11089](https://arxiv.org/abs/2502.11089) — Yuan et al. |
| 18 | DeepSeek sparse attention (DSA) | **29 Sep 2025** | model release (DeepSeek-V3.2-Exp) + same-day tech report in the official repo; the V3.2 arXiv paper ([2512.02556](https://arxiv.org/abs/2512.02556)) followed Dec 2025 | [DeepSeek release note](https://api-docs.deepseek.com/news/news250929/) |
| 19 | DroPE | **course record (V4)** | LightningLM V4 cookbook via EAG V5 Session 8 §9 — course record only | evidence boundary stated on the card |

### Honest notes on dating

- **v1, always.** Where a paper has revisions, the timeline uses the v1 submission date, taken from the arXiv listing's submission history — not the revision date, not the conference date, not "the year everyone heard of it."
- **Mechanism launch ≠ famous deployment.** Sliding window is dated to Longformer (Apr 2020), not Mistral (2023); MQA to Shazeer (Nov 2019), not PaLM. The assignment asks when the idea appeared.
- **NTK-aware has no paper** — dating a Reddit post is unusual, so the basis is stated: the post itself plus its citation trail (YaRN cites it as "June 2023" with the exact URL). That a production mechanism launched as a forum post is itself a finding about the field's tempo, and the card says so.
- **DroPE is a course record.** The available record establishes *that* a recalibration called DroPE was applied before annealing and *what it achieved* (8K → 256K); it does not establish the algorithm. The card stops at the evidence boundary rather than inventing a mechanism — Session 7's discipline applied to Session 8's material.

## Repo structure

```
.
├── index.html    # the entire app — markup, styles, widgets, data (no build step)
├── dates.json    # machine-readable dates & sources table (mirrors the ledger in-app)
└── README.md     # this file
```

## Verification performed before shipping

- HTML tag balance: 224/224 div, 19/19 article, 4/4 section.
- JS: `node --check` clean; full-page jsdom run — all 5 widgets render, 19 scrubber buttons, 19 source rows, zero runtime errors.
- Widget math: softmax rows sum to 1.0000; mask-off measurably leaks weight onto future tokens; the cache calculator reproduces the lesson's yardstick (6.44 GB / 51.54 GB) exactly.
- Every source URL in the table was the page the date was read from.

## Deploy

Static site — drag the folder into Netlify, or:

```bash
netlify deploy --prod --dir .
```

---

*Session 8 of a continuous arc: [S3 · Akshara-40B corpus plan](https://gaurav-eagv5-s3.netlify.app) → S4 · Shuddhi → S5 · Mishran → S6 · Pravaah → S7 · Ananta → **S8 · The Price of Attention**.*
