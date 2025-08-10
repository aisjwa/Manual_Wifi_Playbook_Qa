
# Test Strategy (IoT + Wi‑Fi)

## Scope
Validate a consumer IoT device that connects via Wi‑Fi and publishes telemetry (MQTT/HTTP). Include onboarding, connectivity, security, telemetry integrity, and mobile‑app interaction (high level).

## Quality Attributes
- **Reliability** (disconnect/reconnect, packet loss tolerance)
- **Performance** (latency, perceived time to ready)
- **Security** (authn, TLS if applicable, credentials hygiene)
- **Usability** (onboarding clarity, error messages)
- **Compatibility** (2.4/5 GHz, common phone OS versions)

## Environments
- Lab router/AP (2.4 & 5 GHz), public internet access
- Test accounts, demo broker
- Simulated sensor data when hardware unavailable

## Entry / Exit
- **Entry:** Build available; smoke passes; lab ready.
- **Exit:** Critical/High defects closed or waived; KPIs met; test report signed.

## Approach
- Risk‑based selection for depth vs. breadth.
- Session‑based exploratory testing to find edge cases quickly.
- Traceability to requirements for coverage proof.
