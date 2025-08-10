
# Diagrams (Mermaid)

## IoT Topology
```mermaid
flowchart LR
  Sensor -->|Wi‑Fi| Router --> Internet --> Cloud[(Demo Broker)]
  App((Mobile App)) --> Router
  Cloud --> Dashboard
```

## Mesh Wi‑Fi
```mermaid
flowchart LR
  GW((Gateway)) --- SAT1((Satellite 1)) --- SAT2((Satellite 2))
  Phone --> GW
  Device --> SAT1
```
