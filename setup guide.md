# Setup Guide

This guide lists what you need to set up for CropWise based on the docs in `ai/`.

## 1) Accounts and Access

- Supabase account and project access
- Mapbox account and token access
- Expo account (for Expo and EAS Build)
- Unity account (for Unity Hub and AR Foundation workflow)
- GitHub account (recommended for source control and CI)
- Google Play Console and Apple Developer account (only for production release)

## 2) Local Machine Setup (Windows)

- Git
- Node.js LTS
- npm (on PowerShell, use `npm.cmd` if execution policy blocks `npm.ps1`)
- Android Studio (SDK, platform tools, emulator)
- JDK 17 (Android builds)
- Python 3.12+ and `pip`
- Unity Hub
- Unity Editor 2022 LTS (recommended) with Android/iOS build support

## 3) Mobile App Stack Setup

From the architecture docs, app stack should include:

- React Native + Expo
- TypeScript
- Expo Router
- `@rnmapbox/maps`
- `onnxruntime-react-native`
- SQLite layer (`op-sqlite`)
- Supabase client SDK

You should also configure app permissions for:

- Camera (AR workflow)
- Location (farm pinning and geospatial context)
- Motion/compass sensors
- Local storage

## 4) AR Module Setup (Unity)

Set up Unity AR module with:

- AR Foundation
- ARCore support (Android)
- ARKit support (iOS)
- World anchor workflow for:
  - Boundary corner capture
  - Coconut tree pin capture
  - Compass and sun-path metadata

Set up a React Native native bridge so the mobile app can:

- Launch AR session
- Receive boundary points, coconut points, and AR metadata
- Save AR result to local SQLite

## 5) Backend Setup (Supabase + PostGIS)

Create a Supabase project and enable:

- Auth
- PostgreSQL
- PostGIS extension
- Storage
- Realtime
- Edge Functions

Create schema and tables from `ai/erd.md`, including:

- `farms`, `farm_boundary_points`, `coconut_trees`, `ar_sessions`
- `barangays`, `soil_zones`
- `crop_catalog`
- `guild_recommendations`, `guild_recommendation_items`
- `placement_blueprints`, `placement_cells`
- `model_registry`

Seed initial data:

- San Pablo City barangays
- Soil zones (with geometry)
- Crop catalog with maturity ranges and spacing

## 6) AI Platform Setup (Python)

Set up Python training environment with:

- PyTorch
- ONNX export tooling
- SHAP for explainability

Pipeline requirements from docs:

- Model 1: Guild recommendation
- Model 2: Spatial placement
- Enforce hard 60-90 day maturity rule before final output
- Export deployable ONNX models for mobile inference
- Register model versions in `model_registry`

## 7) Offline-First Setup

Implement and test:

- Local-first writes to SQLite
- Retry-safe and idempotent sync queue
- Sync to Supabase when network is available
- Local ONNX inference when offline

## 8) Environment Configuration (Expected)

Define project environment values for at least:

- Supabase URL
- Supabase anon key
- Mapbox token
- Model storage/registry location

## 9) Minimum MVP Setup Checklist

- [ ] Can register/login user
- [ ] Can create/select farm and save map pin
- [ ] Can run AR boundary + coconut pin capture
- [ ] Can resolve soil-zone context via geospatial lookup
- [ ] Can run Model 1 locally and apply 60-90 day rule
- [ ] Can save recommendation locally when offline
- [ ] Can sync saved records to Supabase when online

## 10) Missing Information You Still Need to Decide

The docs do not yet specify these implementation details:

- Exact package versions
- Final environment variable names
- Exact Unity-to-React-Native payload contract
- Migration files and indexing strategy
- Model artifact versioning and release process details

Assumption used in this guide: you are setting up for MVP first, then expanding to Model 2 blueprint and explainability enhancements in later phases.
