# Readiness Probe Runbook (rg1704)

Generated: `2026-12-01T04:54:44.697Z`

## Threshold Policy
- Interval: `5000ms`
- Timeout: `1500ms`
- Consecutive failures before drain: `3`

## Recovery Steps
1. Inspect upstream pool latency metrics.
2. Verify health endpoint returns HTTP 200 within budget.
