# Submission: column-locked

**98.8% net repair vs stock 22.2% (+76.6 points)** on the scored settings (ROWS=50, PRESET=medium, SEED=12345). 0 clean cells broken, one 1.93 GB local model, 51.2 net repair per GB, 100% local.

**Second seed (SEED=777): 94.1% vs stock 58.8% (+35.3)**, 1 clean cell broken. Card: [`fight-card-seed777.md`](fight-card-seed777.md). A live rerun of the scored settings in the video gave 96.3% vs 23.5% (+72.8): small models aren't fully deterministic, so expect a few points of wobble.

## 1. Fight card

Scored settings, pasted as written (also in [`fight-card-seed12345.md`](fight-card-seed12345.md) and `.json`):

# Fight card: Otari Fight Night

**column-locked** beat the stock team by **+76.6 points**: net repair 98.8% vs 22.2% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T18:54:40+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 27.2.1 (arm64)
- CPU: Apple M4
- RAM: 16 GB
- GPU: Apple M4 (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 22.2% | **98.8%** (+76.6) |
| Problems fixed | 43 / 81 | 80 / 81 |
| Clean cells broken | 25 | 0 |
| Cells exactly right (reference) | 76.2% | 98.0% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 40 |
| Request seconds (including failures) | 181.3 | 382.1 |
| Requests | 12 | 57 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 11.5 | 51.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 17.6%, amount 84.6%, category 53.6%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 94.1%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 57 |
| Errors | 0 | 0 |
| Prompt tokens | 17576 | 49415 |
| Completion tokens | 6525 | 9928 |
| Avg gateway latency (ms) | 15088 | 6681 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dedupe | qwen2.5:3b | 12 | 58 | 108.3 | 1 | 0 |
| vendor | qwen2.5:3b | 11 | 51 | 59.6 | 0 | 0 |
| amount | qwen2.5:3b | 11 | 51 | 74.7 | 0 | 0 |
| category | qwen2.5:3b | 11 | 51 | 54.6 | 0 | 0 |
| date | qwen2.5:3b | 11 | 51 | 79.9 | 0 | 0 |
| note | qwen2.5:3b | 1 | 3 | 4.9 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dedupe | 7657 | 2972 | 17.9% | 28.3% | ollama: 12 |
| vendor | 8529 | 1469 | 16.8% | 15.6% | ollama: 11 |
| amount | 10120 | 2010 | 20.4% | 19.6% | ollama: 11 |
| category | 10412 | 1343 | 19.8% | 14.3% | ollama: 11 |
| date | 11891 | 2045 | 23.5% | 20.9% | ollama: 11 |
| note | 806 | 89 | 1.5% | 1.3% | ollama: 1 |

Most request time: **dedupe** (28.3%). Most tokens: **date** (23.5%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `42a50d6`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 10572
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `365b2fd5e900`, stock `13571dac3037`.

## 2. Team

One model (`qwen2.5:3b`), six model stages and one plain-code route. No model stage can change a column it doesn't own.

**Why this split.** Net repair punishes a broken clean cell as hard as it rewards a fix. On the scored seed, the stock team (one map stage plus one verify, all columns at once) broke 25 clean cells. So every fixing stage here is a `vote` with a single voter: the referee takes back only that stage's column, and a wrong answer can't spill into another one. This team broke 0.

| Stage | Type | What it does |
|---|---|---|
| `dedupe` | map | Nominates every row with `"drop": true`. The referee's plain-code guard then deletes junk (empty id) and extra copies of an id, and refuses to delete the last copy of a real row. Those refusals are the 40 "real rows a model tried to delete" on the card. The model never has to spot a duplicate across batches. |
| `vendor`, `amount`, `category`, `date` | vote, 1 column each, batch 5 | The prompts carry the generator's facts (31 vendors, the vendor→category table, synonyms, 7 date formats, the fixed year) plus a few-shot example. The model echoes a grounding key before each answer (`was` = the value it received; the vendor before the category; the row's own category before a swapped amount), so it can't copy a value from a neighbouring row. |
| `notes` | route (no model) | Sends only notes with curly quotes or doubled inner spaces to the `note` vote. The route compares values with outer whitespace stripped, so a note that is messy only at its edges (`"  gift"`) can't be told apart from a clean one and passes through. That's a known gap: note repair was 50% on seed 777. |

**Did each stage change the result?** Same seed (12345), same machine, one stage removed each time. The cards are in [`ablations/`](ablations/).

| Run | Net repair | Clean cells broken | Dupes / junk kept | Request seconds |
|---|---|---|---|---|
| Full team | **98.8%** | 0 | 1 / 0 | 382 |
| Without `dedupe` | 66.7% | 15 | 5 / 3 | 347 |
| Without the `notes` route (note vote on every row) | 98.8% | 0 | 1 / 0 | 441 |

- `dedupe` is worth **+32.1 points** for 35 seconds: the later stages see 51 rows instead of 58.
- The route doesn't change the score on this seed, but it saves 58 s and 10 requests, which counts for pound for pound.
- The four column stages are what get from 0 to the 80 repairs. Per-column repair on the card: date, amount, category and note at 100%, vendor at 94.1%.

**Tried and dropped:** `qwen2.5:1.5b` and `qwen3:1.7b`, which would have roughly halved the weights. In my early sandbox tests (not on any card), neither could do the vendor→category lookup, so the team stays on 3B.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

- Ollama wasn't even on my Mac, so `brew install ollama` first. Then the first `ollama pull qwen2.5:3b` died with `pull model manifest: Get "https://registry.ollama.ai/v2/library/qwen2.5/manifests/3b": EOF`. Retried, worked. Repro: `brew services start ollama`, pull right away.
- The answer-key check flagged fake ids in my few-shot examples (`T0042`) because it matches any T + 4 digits. Fair rule, but I only found out after a full 6-min fight. Run that check before the fight, or give us `make check-prompts`.
- Every fight reruns the stock team, 3-4 min each at ROWS=50 on an M4 16 GB. Cache stock per seed + stock sha and you save about a third of the iteration time, ablations included.

**What did you look for in Otari (dashboard, logs, config) and not find?**

- Per-stage numbers in Otari itself. The dashboard splits by team key, but my team has six model stages and the per-stage breakdown only lives in the fight card. A per-stage tag or header shown in the dashboard and I'd see the slow stage without rerunning.
- Prompt and response side by side for each logged request. When a stage copied a value from the wrong row, that's exactly what I needed.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for local models I run more than once. One gateway, per-key usage, $0 pricing on local models, and comparing two teams on the same box was easy. Per-stage tagging is what would make it a daily driver for me.

## 4. Video

https://youtu.be/9i0sGtOPkrE (95 s, my screen and my voice. It includes a live rerun on the scored settings: **96.3% vs stock 23.5% (+72.8)**, 0 broken, saved under `runs/20261202T223452162289Z` on my machine.)

---
Built with Claude as the coding agent, inside the AGENTS.md fence: only `team.yml`, `prompts/lock-*.md`, `ablations/` and this file changed.
