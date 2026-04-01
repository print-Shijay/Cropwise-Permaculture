# AI Pipeline

CropWise uses two specialized models that run sequentially.

- Model 1 (Guild Recommender): decides what crops to plant.
- Model 2 (Spatial Placement): decides where to plant each crop.

## Mermaid AI Flow

```mermaid
flowchart LR
    A[Farm Context Input\nCoconut baseline\nSoil profile\nSeason\nBarangay climate context] --> B[Feature Builder]
    B --> C[Model 1 - Guild Recommender]
    C --> D[Candidate Crops + Role Scores]
    D --> E[Rule Engine\nEnforce 60-90 day maturity]
    E --> F[Final Guild List]

    G[Spatial Input\nBoundary polygon\nCoconut points\nShade zones\nSun path] --> H[Spatial Feature Grid]
    F --> I[Model 2 - Placement]
    H --> I
    I --> J[Cell-Level Crop Assignment]
    J --> K[Blueprint Generator]
    K --> L[UI Output + Sync Payload]
```

## Model 1: Guild Recommender

Inputs:

- Coconut anchor context
- Soil pH, NPK, moisture, organic matter
- Rainfall class, elevation class, season/month
- Farm area and interspace indicators

Outputs:

- Ranked crops
- Guild role labels
- Confidence scores
- XAI reason payload

Rules:

- Hard-filter outputs to crops with maturity window inside 60-90 days.

## Model 2: Spatial Placement

Inputs:

- Farm boundary geometry
- Coconut tree positions and canopy radius
- Shade zones and sun path
- Final guild crops from Model 1
- Crop spacing and light requirements

Outputs:

- Placement cells per crop
- Spacing-safe coordinate layout
- Blueprint-ready zone summary

## Training and Deployment Lifecycle

```mermaid
flowchart TD
    A[Curated Agronomic Dataset] --> B[PyTorch Training]
    B --> C[Validation and Metrics]
    C --> D[ONNX Export]
    D --> E[Model Registry]
    E --> F[Mobile Download and Cache]
    F --> G[On-Device Inference]
    G --> H[Farmer Feedback and Outcome Data]
    H --> A
```

## Explainability

- Use SHAP during training and validation.
- Save top reasons per recommendation item for transparent UI explanations.
