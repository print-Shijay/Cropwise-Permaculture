# Data Pipeline

This pipeline defines how farm data moves from field capture to recommendation, sync, and model feedback.

## Mermaid Data Flow

```mermaid
flowchart TD
    A[Farmer Login] --> B[Load Farm or Create Farm]
    B --> C[Map Pin Capture]
    C --> D[AR Session Start]
    D --> E[Boundary Corners World Anchors]
    E --> F[Coconut Tree Pins]
    F --> G[Compass and Sun Path Capture]
    G --> H[Build Geometry and Shade Zones]

    H --> I[Local SQLite Save]
    I --> J[Offline Queue]

    I --> K[Local ONNX Inference]
    K --> L[Guild Recommendation Output]
    L --> M[Spatial Placement Output]
    M --> N[Blueprint View]

    J --> O{Network Available?}
    O -- No --> P[Keep Local and Retry]
    O -- Yes --> Q[Sync to Supabase]

    Q --> R[PostGIS Soil Zone Validation]
    R --> S[Persist Farm, AR, Guild, Blueprint]
    S --> T[Analytics and Monitoring]

    S --> U[Feedback Labels from Farmer]
    U --> V[Training Dataset Update]
```

## Pipeline Stages

1. Field Capture

- Capture farm pin, AR boundary points, coconut points, and sun-related metadata.
- Save immediately to local SQLite for safety.

2. Local AI Execution

- Run Model 1 and Model 2 on-device with ONNX runtime.
- Render recommendation and blueprint even when offline.

3. Sync and Validation

- Push unsynced records when online.
- Run PostGIS checks and relational integrity checks in Supabase.

4. Learning Loop

- Store farmer actions and outcomes for future model retraining.

## Data Quality Rules

- No recommendation should be marked final if required geometry data is missing.
- 60-90 day crop filter is mandatory before recommendation item persistence.
- AR sessions should include drift score for confidence and QA tracking.
