# Research decision diagrams

## Signal selection

```mermaid
flowchart TD
    S[Contract observation] --> F{Common filters pass?}
    F -->|No| X[Record rejection reason]
    F -->|Yes| D[D · Control]
    F -->|Yes| H{Lower high?}
    H -->|No| N[Defer A, B and C]
    H -->|Yes| P{Confirmed decline of at least 20 percent?}
    P -->|Yes| B[B · Recheck price]
    P -->|Yes| A[A · Structural stop]
    P -->|Yes| C[C · Volatility stop]
    P -->|No| O{USD open interest down at least 15 percent?}
    O -->|Yes| A
    O -->|Yes| C
    O -->|No| N
    A --> R[Check each portfolio risk budget]
    B --> R
    C --> R
    D --> R
```

Evaluate D independently. If the price recovers above the threshold before entry, B fails even after passing the initial screen.

## Two lines of evidence

```mermaid
flowchart LR
    H[Hourly prices for seven assets] --> E[135 events]
    E --> K[Compare exit rules]
    S[Complete observations] --> V[Four variants A through D]
    V --> T[Closed trades]
    T --> M[All trade results]
    T --> P[Paired trade results]
```

Only the first path produced the [historical benchmark values](../research-results/README.md).

[MTS index](../README.md)
