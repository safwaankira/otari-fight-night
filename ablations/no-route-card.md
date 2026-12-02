# Fight card: Otari Fight Night

**ablation-no-route** beat the stock team by **+74.1 points**: net repair 98.8% vs 24.7% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T19:40:07+00:00.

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
| Team file | `teams/stock.yml` | `ablations/no-route.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 24.7% | **98.8%** (+74.1) |
| Problems fixed | 44 / 81 | 80 / 81 |
| Clean cells broken | 24 | 0 |
| Cells exactly right (reference) | 77.0% | 98.0% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 40 |
| Request seconds (including failures) | 188.0 | 440.5 |
| Requests | 12 | 67 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.8 | 51.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 17.6%, amount 92.3%, category 53.6%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 94.1%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 67 |
| Errors | 0 | 0 |
| Prompt tokens | 17574 | 58390 |
| Completion tokens | 6521 | 11115 |
| Avg gateway latency (ms) | 15648 | 6554 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dedupe | qwen2.5:3b | 12 | 58 | 111.8 | 1 | 0 |
| vendor | qwen2.5:3b | 11 | 51 | 60.2 | 0 | 0 |
| amount | qwen2.5:3b | 11 | 51 | 77.3 | 0 | 0 |
| category | qwen2.5:3b | 11 | 51 | 57.1 | 0 | 0 |
| date | qwen2.5:3b | 11 | 51 | 80.7 | 0 | 0 |
| note | qwen2.5:3b | 11 | 51 | 53.3 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dedupe | 7657 | 3094 | 15.5% | 25.4% | ollama: 12 |
| vendor | 8529 | 1459 | 14.4% | 13.7% | ollama: 11 |
| amount | 10120 | 2010 | 17.5% | 17.5% | ollama: 11 |
| category | 10412 | 1343 | 16.9% | 13.0% | ollama: 11 |
| date | 11891 | 2020 | 20.0% | 18.3% | ollama: 11 |
| note | 9781 | 1189 | 15.8% | 12.1% | ollama: 11 |

Most request time: **dedupe** (25.4%). Most tokens: **date** (20.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `42a50d6`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 10572
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=ablations/no-route.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `03c329c676ca`, stock `13571dac3037`.
