
# Test Plan – Wi‑Fi (Manual)

## Objectives
- Validate association on 2.4/5 GHz, DHCP, DNS resolution.
- Measure signal stability at fixed test points.
- Basic throughput check with speedtest/iperf (observer notes).

## Scenarios
- Connect to **DEMO_WIFI** (open/WPA2), verify IP + internet.
- Roam between nodes (if mesh), record perceived outage time.
- Channel/band steering sanity.

## KPIs
- Assoc success ≥ 99%
- P95 ping latency ≤ 50 ms; packet loss < 1%
- Handover < 1500 ms (stopwatch estimate acceptable for manual)
