# CropWise AI Coding Docs

This folder is the planning and architecture source of truth for implementation.

Project focus:

- Location target: San Pablo City, Laguna
- Geographic granularity: barangay level
- Main crop context: coconut monocrop transition to permaculture
- Crop constraint: only 60-90 day crops for recommendations
- Mobile requirement: offline-first farmer workflow
- AR requirement: world-anchor corner and tree pinning (Measure app behavior)

## File Map

- overview.md: product vision, constraints, scope
- tech-stack.md: chosen stack and technical rationale
- emerging-technology.md: modern technologies used and why
- features.md: detailed feature list and release phasing
- erd.md: relational data model (Supabase/PostgreSQL + PostGIS)
- data-pipeline.md: end-to-end data movement from field capture to analytics
- ai-pipeline.md: two-model AI pipeline and inference flow
- system-architecture.md: component-level architecture and offline sync
- app-screen-flow.md: user journey and mobile screen flow

## How To Use This Folder During Coding

1. Read overview.md before creating modules.
2. Follow erd.md for schema and migrations.
3. Implement APIs and sync logic from data-pipeline.md.
4. Implement model services from ai-pipeline.md.
5. Build screens according to app-screen-flow.md.

## Implementation Principle

- Keep coconut as the permanent anchor crop.
- Always enforce 60-90 day constraints before final recommendation output.
- Preserve offline usability for all critical farmer actions.
- Treat AR capture as field truth for farm geometry.
