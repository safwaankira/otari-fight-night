# Fight card: Otari Fight Night

**ablation-no-dedupe** beat the stock team by **+46.9 points**: net repair 66.7% vs 19.8% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T19:49:35+00:00.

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
| Team file | `teams/stock.yml` | `ablations/no-dedupe.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 19.8% | **66.7%** (+46.9) |
| Problems fixed | 42 / 81 | 69 / 81 |
| Clean cells broken | 26 | 15 |
| Cells exactly right (reference) | 75.5% | 84.5% |
| Duplicates kept | 0 | 5 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 3 |
| Rows a model lost or garbled (kept as-is) | 11 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 42 | 0 |
| Request seconds (including failures) | 220.4 | 346.9 |
| Requests | 12 | 49 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 10.3 | 34.6 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 17.6%, amount 84.6%, category 50.0%, note 33.3%

Repair rate per column, yours: date 85.0%, vendor 76.5%, amount 92.3%, category 85.7%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 49 |
| Errors | 0 | 0 |
| Prompt tokens | 17575 | 45683 |
| Completion tokens | 6407 | 7986 |
| Avg gateway latency (ms) | 18347 | 7054 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| vendor | qwen2.5:3b | 12 | 58 | 71.5 | 0 | 0 |
| amount | qwen2.5:3b | 12 | 58 | 91.7 | 0 | 0 |
| category | qwen2.5:3b | 12 | 58 | 82.9 | 0 | 0 |
| date | qwen2.5:3b | 12 | 58 | 96.9 | 0 | 0 |
| note | qwen2.5:3b | 1 | 3 | 3.9 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| vendor | 9349 | 1754 | 20.7% | 20.6% | ollama: 12 |
| amount | 11084 | 2314 | 25.0% | 26.4% | ollama: 12 |
| category | 11414 | 1639 | 24.3% | 23.9% | ollama: 12 |
| date | 13030 | 2190 | 28.4% | 27.9% | ollama: 12 |
| note | 806 | 89 | 1.7% | 1.1% | ollama: 1 |

Most request time: **date** (27.9%). Most tokens: **date** (28.4%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `42a50d6`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 9557
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=ablations/no-dedupe.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `e2e2d33cbe25`, stock `13571dac3037`.
