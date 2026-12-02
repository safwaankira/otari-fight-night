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
