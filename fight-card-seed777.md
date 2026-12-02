# Fight card: Otari Fight Night

**column-locked** beat the stock team by **+35.3 points**: net repair 94.1% vs 58.8% on 50 rows (58 messy, 85 problems), preset `medium`. Generated 2026-12-02T19:08:43+00:00.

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
| Net repair | 58.8% | **94.1%** (+35.3) |
| Problems fixed | 56 / 85 | 81 / 85 |
| Clean cells broken | 6 | 1 |
| Cells exactly right (reference) | 86.0% | 98.0% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 12 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 46 | 40 |
| Request seconds (including failures) | 210.5 | 427.3 |
| Requests | 12 | 53 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 30.5 | 48.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 88.0%, vendor 36.8%, amount 100.0%, category 45.8%, note 75.0%

Repair rate per column, yours: date 96.0%, vendor 100.0%, amount 100.0%, category 95.8%, note 50.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 53 |
| Errors | 0 | 0 |
| Prompt tokens | 17524 | 46433 |
| Completion tokens | 6837 | 10157 |
| Avg gateway latency (ms) | 17515 | 8035 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dedupe | qwen2.5:3b | 12 | 58 | 125.9 | 0 | 0 |
| vendor | qwen2.5:3b | 10 | 50 | 55.7 | 0 | 0 |
| amount | qwen2.5:3b | 10 | 50 | 96.1 | 0 | 0 |
| category | qwen2.5:3b | 10 | 50 | 70.5 | 0 | 0 |
| date | qwen2.5:3b | 10 | 50 | 76.6 | 0 | 0 |
| note | qwen2.5:3b | 1 | 2 | 2.5 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dedupe | 7698 | 3506 | 19.8% | 29.5% | ollama: 12 |
| vendor | 7936 | 1381 | 16.5% | 13.0% | ollama: 10 |
| amount | 9395 | 1956 | 20.1% | 22.5% | ollama: 10 |
| category | 9658 | 1300 | 19.4% | 16.5% | ollama: 10 |
| date | 11001 | 1953 | 22.9% | 17.9% | ollama: 10 |
| note | 745 | 61 | 1.4% | 0.6% | ollama: 1 |

Most request time: **dedupe** (29.5%). Most tokens: **date** (22.9%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `42a50d6`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 10572
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=777 PRESET=medium ROWS=50 make fight`. Messy file sha256 `435f77353445`. Team file sha256 `365b2fd5e900`, stock `13571dac3037`.
