# Overview

## Problem Statement

Many farms in San Pablo City are coconut monocrops. This setup wastes interspace, reduces biodiversity, and increases risk when coconut prices or yields drop.

## Product Goal

CropWise helps farmers keep coconut as the main long-term crop while adding short-cycle permaculture guild crops in the coconut interspace.

## Core Constraints

- Main crop baseline: coconut
- Recommendation window: only crops maturing in 60-90 days
- Spatial context: recommendations must use actual farm geometry
- Soil context: must use admin-defined soil area data via barangay and geospatial lookup
- Connectivity context: app must work offline during field work

## What Success Looks Like

- Farmer maps boundary and coconut tree locations in one AR workflow.
- App generates a guild that is ecologically supportive to coconut.
- App generates exact placement blueprint inside the farm boundary.
- Farmer understands recommendations through clear explainability output.

## In Scope (Initial Release)

- Mobile-first farmer app
- World-anchor AR for boundary and coconut pinning
- Compass and sun-path based shade zoning
- Two-model AI pipeline (guild and placement)
- Offline inference with ONNX
- Sync to Supabase when online

## Out of Scope (Initial Release)

- IoT sensor hardware integration
- Continuous background geotracking
- Full autonomous drone mapping

## Location Model

- City: San Pablo City
- Local unit for operational analytics: barangay
- Soil and climate lookup: geospatial zone match, then barangay fallback
