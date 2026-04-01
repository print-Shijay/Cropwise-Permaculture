# Emerging Technology Used

## 1) World-Anchor Augmented Reality

- Uses ARCore/ARKit world anchors through Unity AR Foundation.
- Boundary corners and coconut pins remain fixed in real-world space while user walks.

Value:

- Field mapping becomes intuitive and measurable like phone measure tools.

## 2) Geospatial Intelligence with PostGIS

- Spatial queries detect matching soil zone from farm location/boundary.
- Supports polygon-level analytics and barangay-aware reporting.

Value:

- Accurate location-aware recommendation context without manual geometry code.

## 3) On-Device AI Inference (ONNX Runtime)

- Models run on phone even without connectivity.
- Enables low-latency recommendations in remote farm settings.

Value:

- Core recommendation workflow remains available offline.

## 4) Multi-Model Agronomic AI

- Model A selects guild crops and role labels.
- Model B places selected crops in farm geometry by light and spacing constraints.

Value:

- Separates what to plant from where to plant for better maintainability and accuracy.

## 5) Explainable AI (XAI)

- SHAP-based feature attribution for each recommendation.
- Clear reason output for farmer trust and extension worker validation.

Value:

- Improves adoption and supports auditability.

## 6) Offline-First Mobile Sync

- Local SQLite cache for farms, AR captures, recommendations, and blueprint output.
- Background sync to Supabase when online.

Value:

- Protects field productivity despite unstable network.
