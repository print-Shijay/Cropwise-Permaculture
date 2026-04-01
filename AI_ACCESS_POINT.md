# CropWise AI Access Point

This file is the main entry point for AI conversation context in this project.

## Primary Rule

Before answering any CropWise question, always check the docs in the `docs/ai/` folder first.

## Read Order

1. `docs/ai/overview.md` (high-level project context)
2. `docs/ai/features.md` (product features)
3. `docs/ai/system-architecture.md` (technical architecture)
4. Any other `docs/ai/*.md` file needed for the specific question

## Response Guidelines

- Use information from `docs/ai/` as the source of truth.
- If information is missing, say what is missing and state your assumption clearly.
- If files conflict, point out the conflict and ask for clarification.
- Keep answers aligned with the project docs.
