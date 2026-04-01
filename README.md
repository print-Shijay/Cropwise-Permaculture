# CropWise

<div align="center">

### Coconut-first permaculture planning for real farms

Offline-first mobile workflows + world-anchor AR mapping + on-device AI recommendations.

![Status](https://img.shields.io/badge/status-planning%20%2F%20docs-blue)
![Platform](https://img.shields.io/badge/platform-mobile-success)
![Offline](https://img.shields.io/badge/offline--first-enabled-brightgreen)
![AR](https://img.shields.io/badge/AR-world%20anchors-orange)
![AI](https://img.shields.io/badge/AI-ONNX%20on--device-9cf)
![Backend](https://img.shields.io/badge/backend-Supabase-3ECF8E)

</div>

## Why CropWise

Many farms in San Pablo City are coconut monocrops. CropWise helps farmers keep coconut as the long-term anchor crop while using interspace for short-cycle companion crops that mature in 60-90 days.

### Core Value

- Preserve coconut as the baseline crop.
- Add ecologically supportive companion crops.
- Use actual farm geometry from AR capture.
- Keep critical workflows usable without internet.

## Problem to Solution

| Problem                                        | CropWise Approach                                |
| ---------------------------------------------- | ------------------------------------------------ |
| Coconut monocrop risk and underused interspace | Recommend coconut-supportive guild crops         |
| Farm geometry is hard to capture accurately    | World-anchor AR boundary and coconut pinning     |
| Advice can be generic and hard to trust        | Context-aware AI + explainability output         |
| Field connectivity is unreliable               | Offline-first capture, inference, and sync queue |

## What It Does

### Farmer Workflow

```mermaid
flowchart TD
		A[Splash] --> B[Login / Register]
		B --> C[Home Dashboard]
		C --> D[My Farms]
		D --> E[Create or Select Farm]
		E --> F[Map Pin]
		F --> G[AR Session]
		G --> H[Boundary Capture]
		H --> I[Coconut Tree Capture]
		I --> J[Compass + Sun Path]
		J --> K[Run AI Recommendation]
		K --> L[Guild Crops 60-90 Days]
		L --> M[Placement Blueprint]
		M --> N[Explainability]
		N --> O[Save Offline]
		O --> P{Network Available?}
		P -- Yes --> Q[Sync to Supabase]
		P -- No --> R[Queue and Retry]
```

### AI Pipeline

```mermaid
flowchart LR
		A[Farm + Soil + Season Context] --> B[Model 1 Guild Recommender]
		B --> C[Rule Engine: keep only 60-90 day crops]
		C --> D[Final Guild List]
		E[Boundary + Coconut + Shade + Sun Path] --> F[Model 2 Spatial Placement]
		D --> F
		F --> G[Blueprint Coordinates + Spacing Plan]
```

## Feature Highlights

- Farm registration and location pinning.
- AR boundary capture with world anchors.
- AR coconut tree mapping with canopy context.
- Compass and sun-path based shade zoning.
- Soil and barangay context auto-enrichment via geospatial lookup.
- Two-model AI pipeline:
  - Model 1: guild crop recommendation.
  - Model 2: spatial placement blueprint.
- Explainability panel for recommendation trust.
- Offline-first local writes, local inference, and retry-safe sync.

## Technical Architecture

```mermaid
flowchart LR
		subgraph Mobile[React Native Mobile App]
			A[UI Screens]
			B[Local SQLite]
			C[ONNX Runtime]
			D[Sync Engine]
			E[Map Module]
			F[AR Launch Bridge]
		end

		subgraph AR[Unity AR Module]
			G[AR Foundation]
			H[World Anchors]
			I[Boundary + Coconut Capture]
			J[Compass + Sun Path]
		end

		subgraph Cloud[Supabase]
			K[Auth]
			L[PostgreSQL]
			M[PostGIS]
			N[Storage]
			O[Realtime]
			P[Edge Functions]
		end

		subgraph AI[Python AI Platform]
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

## Tech Stack

| Layer        | Stack                                                         |
| ------------ | ------------------------------------------------------------- |
| Mobile App   | React Native + Expo, TypeScript, Expo Router                  |
| AR           | Unity AR Foundation, ARCore, ARKit                            |
| Mapping      | @rnmapbox/maps, PostGIS                                       |
| Backend      | Supabase, PostgreSQL, Auth, Storage, Realtime, Edge Functions |
| AI           | Python, PyTorch, ONNX, onnxruntime-react-native, SHAP         |
| Offline Data | SQLite (op-sqlite), sync queue                                |
| Build        | Expo EAS Build                                                |

## Repository Layout

```text
.
|-- AI_ACCESS_POINT.md
|-- README.md
|-- setup guide.md
|-- ai/
|-- ar/
|-- backend/
|-- docs/
|   `-- ai/
|-- mobile/
```

## Source of Truth Docs

Read these first for implementation:

1. `docs/ai/overview.md`
2. `docs/ai/features.md`
3. `docs/ai/system-architecture.md`
4. Remaining `docs/ai/*.md` as needed

## Current Project Status

This repository is currently in planning and architecture phase.

- Strong documentation baseline is available.
- App, backend, and AI runtime implementation folders are prepared.
- Production code scaffolding and integrations are the next build step.

## MVP Scope

- Authentication and farm creation.
- Map pin and AR boundary + coconut capture.
- Soil-zone lookup.
- Model 1 recommendation with mandatory 60-90 day filter.
- Local storage and offline queue.

## Setup Snapshot

### Prerequisites

- Node.js LTS
- npm (on PowerShell, use `npm.cmd` if `npm.ps1` is blocked)
- Android Studio + SDK
- JDK 17
- Python 3.12+
- Unity Hub + Unity 2022 LTS
- Supabase and Mapbox accounts

### Platform Accounts

- Supabase
- Mapbox
- Expo (and EAS Build)
- Unity
- GitHub

## Non-Negotiable Product Rules

- Coconut remains the anchor crop context.
- Final recommendation output must only include crops in the 60-90 day maturity window.
- AR geometry capture is treated as field truth for boundary/tree placement.
- Critical field actions must remain available offline.

## Roadmap

### Phase 1 (MVP)

- Auth, farm creation, map pinning.
- AR boundary and coconut pin capture.
- Soil-zone lookup.
- Model 1 recommendation + 60-90 day rule.
- Local storage + sync queue.

### Phase 2

- Model 2 spatial placement blueprint.
- Improved sun-path and shade zoning.
- Explainability panel.

### Phase 3

- Feedback loop and retraining dataset capture.
- Seasonal optimization and recommendation quality scoring.

## Contributing

Contributions should stay aligned with the architecture docs in `docs/ai/`.

When adding implementation:

1. Keep offline-first behavior for field-critical paths.
2. Enforce the 60-90 day crop rule before persistence.
3. Include model version tags with generated recommendations.

## License

License is not defined yet.
