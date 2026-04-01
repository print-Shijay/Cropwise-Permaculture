# Features

## Core Product Features

### 1) Farm Registration and Pinning

- Farmer creates a farm record and drops map pin.
- App stores location and runs soil-zone lookup.

### 2) AR Boundary Capture (World Anchor)

- Farmer walks each corner and pins boundary points in AR.
- Pins remain in place while moving.
- App closes polygon and computes area.

### 3) Coconut Tree Mapping in AR

- Farmer pins current coconut tree positions after boundary capture.
- App stores tree location, canopy radius, and optional height estimate.

### 4) Compass and Sun Path Overlay

- Compass shows orientation.
- Sun-path simulation generates light exposure zones.
- Shade projections from coconut canopy feed placement model.

### 5) Soil and Context Auto-Enrichment

- Geospatial lookup links farm to admin-defined soil zone.
- Barangay metadata attached for analytics and recommendation context.

### 6) AI Guild Recommendation (Model 1)

- Inputs: coconut baseline, soil profile, seasonal context.
- Output: companion crops with guild roles.
- Hard rule: keep only crops that mature in 60-90 days.

### 7) AI Spatial Placement Blueprint (Model 2)

- Inputs: boundary geometry, coconut positions, shade zones, guild list.
- Output: crop-by-crop placement coordinates and spacing plan.

### 8) Explainability Panel

- Shows top factors for each suggested crop.
- Designed for farmer and extension worker trust.

### 9) Offline-First Operation

- AR capture, local farm editing, and AI inference available offline.
- Sync queue pushes updates once signal returns.

## Release Phases

### Phase 1 (MVP)

- Auth, farm creation, map pinning
- AR boundary and coconut pin capture
- Soil-zone lookup
- Model 1 recommendation with 60-90 day filter
- Local storage and sync queue

### Phase 2

- Model 2 spatial placement
- Sun-path and shade zoning improvements
- Explainability panel

### Phase 3

- Feedback loop and retraining dataset capture
- Seasonal optimization and recommendation quality scoring
