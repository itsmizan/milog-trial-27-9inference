# miLog trial 27 — 9inference.cloud vs Tokenizer.id

**Tagline:** Compare the resellers.
**Date:** 2026-12-30 (WIB) · **Model compared:** DeepSeek V4.1 Flash 1214 (`deepseek-v4.1-flash-1214`) · **Method:** price the same real workload on two Indonesian OpenAI-compatible, QRIS-paid resellers.

- 9inference.cloud — https://9inference.cloud
- Tokenizer.id — https://tokenizer.id

## 1. The real workload (already paid and used)

An OpenCode session, **`ses_d53647dafffe49L1EAYTqHcN7h`** ("plan-final.md document"), switched to `9inference / deepseek-v4.1-flash-1214` at **variant `high`** on 2026-12-29 11:38:35 UTC and used it until 15:09:09 UTC. Billing figures come from OpenCode's local session database for that window only.

| Metric | Tokens |
|---|---:|
| Assistant turns | 276 |
| Input (non-cached) | 1,464,815 |
| Output (incl. 174,481 reasoning) | 174,546 |
| Cache read | 120,587,904 |
| Cache write | 0 reported |

The user bought **10 TOKS = Rp10,000 via QRIS**. At 9inference PAYG rates (per 1M tokens: input Rp79, cache input Rp79, output Rp200):

```
input   1.464815 × Rp79  = Rp   115.72
output  0.174546 × Rp200 = Rp    34.91
cache 120.587904 × Rp79  = Rp 9,526.44
                       total Rp 9,677.07 ≈ 9.68 TOKS
```

The computed cost matches the 10 TOKS purchase almost exactly (3.2% left).

**Field notes:** worth it as a cheap on-demand API (Rp10k went through ~120M cached + 1.6M fresh tokens in one afternoon). In OpenCode the reasoning-effort selector for this model on 9inference goes up to **`high`, not `max`**. The catalog on 2026-12-30 showed 4 models on the pricing page: Qwen4 35B Abliterated, DeepSeek V4.1 Flash 1017 Fast, Kimi K3.1 Pro, DeepSeek V4.1 Flash 1214.

## 2. PAYG price per 1M tokens

Snapshot: **2026-12-30 09:02 WIB (02:02 UTC)**. 1 TOKS = Rp1,000 = US$0.0553 ⇒ US$1 ≈ Rp18,083.

| Item | 9inference.cloud | Tokenizer.id (dynamic) |
|---|---|---|
| Wallet | TOKS, fixed rupiah rate | USD balance, top-up in IDR at locked rate |
| Min QRIS top-up | Rp10,000 (10 TOKS), no expiry | Rp10,000 |
| Input / 1M | **Rp79** (≈$0.00437) | **$0.010395** (≈Rp188); official $0.30; cap $0.1575 |
| Cache read / 1M | **Rp79** (same as input) | **$0.00104** (≈Rp19) |
| Cache write / 1M | not listed | **$0.012994** (≈Rp235) |
| Output / 1M | **Rp200** (≈$0.01106) | **$0.03861** (≈Rp698); official $1.20; cap $0.585 |
| Models | 4 listed on 2026-12-30 | 50 available (52 listed) |
| Compatibility | OpenAI-compatible `/v1` | OpenAI and Anthropic compatible |

**Tokenizer.id's PAYG price is dynamic and moved on every reload during this test** (input per 1M: $0.012915 → $0.008820 → $0.005183 → $0.010395 within ~7 minutes; output $0.04797 → $0.03276 → $0.019248 → $0.03861). Caps shown in the UI are $0.1575 input / $0.585 output. 9inference's rupiah rates were stable.

## 3. Same workload, both resellers

Using the 09:02:50 WIB snapshot (the values in `screenshots/tokenizer-model-1214-mobile.png`):

| | 9inference.cloud | Tokenizer.id |
|---|---:|---:|
| Input | Rp116 | 1.464815 × $0.010395 = $0.01523 |
| Output | Rp35 | 0.174546 × $0.03861 = $0.00674 |
| Cache read | Rp9,526 | 120.587904 × $0.00104 = $0.12541 |
| **Total** | **Rp9,677 (9.68 TOKS)** | **$0.14738 ≈ Rp2,665 (2.67 TOKS eq.)** |

- At this cache-heavy snapshot (82:1 cache-read to fresh-input), Tokenizer.id PAYG is **~3.6× cheaper**.
- The observed dynamic range during the test was **Rp1,328–Rp3,311** (at input $0.005183 / $0.012915) vs 9inference's fixed Rp9,677.
- At Tokenizer's **cap prices** ($0.1575 in / $0.585 out, assuming cache read stays 10% of input = $0.01575): **$2.232 ≈ Rp40,363** — **~4.2× more expensive** than 9inference.
- Without caching (same 1.464815M input + 0.174546M output only): 9inference **Rp151** vs Tokenizer **Rp198** — 9inference is cheaper for plain chat.
- Cache write: OpenCode reported 0 cache-write tokens for the 9inference window; Tokenizer.id lists a $0.012994/1M cache-write fee, so a workload that creates lots of cache could cost more than the table above.

## 4. Token packages

| 9inference — DeepSeek 1214 only | Price | Per 1M | Validity |
|---|---:|---:|---|
| 100M tokens | Rp15,000 | Rp150 | 5 days |
| 252M tokens | Rp24,500 (or 25 TOKS) | Rp97 | 7 days |
| 504M tokens | Rp45,000 (or 45 TOKS) | Rp89 | 10 days |
| Unlimited, 1 concurrent | Rp15,000 | — | 24 h (2 slots left at capture) |

| Tokenizer.id — CN Pack (1017, 1214, glm-5.3-flash, qwen-3-8-27b) | Price | Per 1M | Validity | Limits |
|---|---:|---:|---|---|
| 1B tokens | Rp150,000 | Rp150 | 30 days | 600 RPM, 30 concurrent |
| 5B tokens | Rp600,000 | Rp120 | 30 days | 600 RPM, 30 concurrent |
| 10B tokens | Rp1,100,000 | Rp110 | 30 days | 800 RPM, 40 concurrent |
| 50B tokens | Rp5,000,000 | Rp100 | 30 days | 1,000 RPM, 60 concurrent |

Tokenizer.id currently shows a site banner coupon `HOHOLIDAY15` for 15% off Token Package. 9inference packages are cheaper per token at every comparable tier and need only Rp15k to start, but are single-model and expire in 5–10 days. Tokenizer.id starts at Rp150k for a pack, but gives 30 days, four model families on one quota, and much higher concurrency.

## 5. Verdict

- **Small on-demand use (like this session): 9inference.cloud.** Rp10k bought 9.68 TOKS of DeepSeek 1214 with fixed rupiah pricing, no expiry, and a working OpenAI-compatible key in OpenCode. Trade-offs: effort caps at `high` (not `max`), only 4 models listed, and cache reads cost the same as normal input (Rp79/1M) — which is where 98% of this session's tokens went.
- **Tokenizer.id PAYG** is worth it only when cache reads dominate **and** its dynamic price is near the floor: at the observed snapshot it was 3.6× cheaper for the same 120.6M-cache-read workload, but the price floats (and rose up to the cap would make it 4.2× more expensive). It also bills cache writes. Check the live price before committing; for non-cached chat it is 1.3× pricier.
- **Token packs:** 9inference wins on entry cost and per-token price; Tokenizer.id's CN Pack wins on validity, model breadth (includes GLM-5.3 Flash and Qwen), and concurrency if you can spend Rp150k+.

## Evidence files

- `screenshots/report.png` — one-page comparison summary
- `screenshots/9inference-pricing.png`, `screenshots/9inference-home.png` — 9inference PAYG table, packages, 10 TOKS = Rp10,000
- `screenshots/tokenizer-model-1214-mobile.png` — Tokenizer.id DeepSeek 1214 card with labels (09:02:50 WIB)
- `screenshots/tokenizer-model-1214.png`, `screenshots/tokenizer-model-full.png` — Tokenizer.id model table at 09:02:27 WIB
- `screenshots/tokenizer-token-pack.png` — Tokenizer.id CN Pack prices
- OpenCode session: `ses_d53647dafffe49L1EAYTqHcN7h` (`plan-final.md document`), 9inference window 2026-12-29 11:38:35–15:09:09 UTC.

Prices and stock are point-in-time snapshots (2026-12-30 09:00–09:03 WIB) and Tokenizer.id PAYG is dynamic.
