# System Architecture

This architecture supports offline-first field operation, world-anchor AR mapping, and geospatially-aware recommendations.

## Mermaid Architecture Diagram

```mermaid
flowchart LR
    subgraph MobileApp[React Native Mobile App]
      A[UI Screens]
      B[Local SQLite]
      C[ONNX Runtime]
      D[Sync Engine]
      E[Map Module]
      F[AR Launch Bridge]
    end

    subgraph ARModule[Unity AR Module]
      G[AR Foundation]
      H[World Anchors]
      I[Boundary + Coconut Capture]
      J[Compass and Sun Path]
    end

    subgraph Cloud[Supabase Backend]
      K[Auth]
      L[PostgreSQL]
      M[PostGIS]
      N[Storage]
      O[Realtime]
      P[Edge Functions]
    end

    subgraph AIPlatform[Python AI Platform]
      Q[PyTorch Training]
      R[SHAP Explainability]
      S[ONNX Export]
      T[Model Registry]
    end

    A --> B
    A --> E
    A --> C
    A --> F

    F --> G
    G --> H
    H --> I
    I --> J
    J --> A

    B --> D
    D --> K
    D --> L
    L --> M
    D --> N
    D --> O
    D --> P

    Q --> R
    Q --> S
    S --> T
    T --> N
    N --> C
```

## Responsibility Split

Mobile app:

- Field workflow, local persistence, offline inference, and sync orchestration.

Unity AR module:

- World-anchor capture for boundary and coconut trees.
- Compass and sun-path metadata generation.

Supabase:

- Relational source of truth and geospatial validation.
- Auth, storage, realtime events.

Python AI platform:

- Training, explainability generation, model packaging.

## Reliability Notes

- Local-first writes prevent field data loss.
- Sync queue must be idempotent and retry-safe.
- Model version tags must be included in every recommendation record.
