# App Screen Flow

This flow describes the farmer mobile journey from onboarding to blueprint generation.

## Mermaid Screen Flow

```mermaid
flowchart TD
    A[Splash] --> B[Login / Register]
    B --> C[Home Dashboard]

    C --> D[My Farms]
    D --> E[Create or Select Farm]

    E --> F[Map Pin Screen]
    F --> G[AR Blueprint Session]

    G --> H[Step 1: Boundary Corners]
    H --> I[Step 2: Coconut Tree Pins]
    I --> J[Step 3: Compass and Sun Path]
    J --> K[AR Summary and Confirm]

    K --> L[Run Recommendation]
    L --> M[Guild Recommendation Screen]
    M --> N[Placement Blueprint Screen]

    N --> O[Explanation Screen]
    O --> P[Save Offline]
    P --> Q{Network Available?}
    Q -- Yes --> R[Sync Success]
    Q -- No --> S[Queued for Sync]
    S --> C
    R --> C

    C --> T[History]
    T --> U[Past Recommendations]
    U --> V[Mark Applied and Add Feedback]
```

## Core Screen Notes

Map Pin Screen:

- Create first farm point and fetch soil zone candidate.

AR Blueprint Session:

- One continuous session for boundary, coconut pins, and sun metadata.

Guild Recommendation Screen:

- Shows crops, role labels, and confidence.
- Enforces 60-90 day maturity filter in visible output.

Placement Blueprint Screen:

- Shows color-coded planting zones and quantity targets.

Explanation Screen:

- Shows plain-language reasons for each suggested crop.

History:

- Tracks what was applied, what was skipped, and outcomes for retraining.
