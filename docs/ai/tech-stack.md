# Tech Stack

## Mobile App

- React Native + Expo
- TypeScript
- Expo Router

Why:

- Fast iteration with native device access
- Strong ecosystem for camera, sensors, location, and offline storage

## AR Layer (World Anchor)

- Unity AR Foundation (recommended for production quality)
- ARCore (Android) and ARKit (iOS) through AR Foundation
- React Native native module bridge to launch AR scene and return results

Why:

- True world-anchor behavior required for boundary corner persistence while walking
- Better stability for long outdoor AR sessions

## Mapping and Geospatial

- @rnmapbox/maps for map rendering and offline tile packs
- PostGIS in Supabase for spatial queries

Why:

- Reliable spatial operations like point-in-polygon and polygon intersections

## Backend

- Supabase
- PostgreSQL (relational data)
- PostGIS extension (geometry/geography)
- Supabase Auth
- Supabase Storage
- Supabase Realtime
- Supabase Edge Functions

Why:

- Relational schema fits farms, crops, recommendations, and blueprint entities
- Native geospatial features reduce custom spatial logic in app code

## AI and Model Runtime

- Python + PyTorch for model training
- ONNX export for deployment
- onnxruntime-react-native for offline on-device inference
- SHAP for explainability generation

Why:

- Keeps model training flexible while enabling lightweight mobile inference

## Offline Data Layer

- SQLite (op-sqlite)
- Sync queue and conflict resolution logic in app layer

Why:

- Field operations must continue without network
- Fast local reads/writes for AR and recommendation artifacts

## Build and Distribution

- Expo EAS Build
- Android output for testing: APK
- Android production output: AAB
