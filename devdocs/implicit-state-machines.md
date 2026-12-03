# State machines in recipe-aggregator

Source snapshot: current primary checkout, branch `codex/random-bug-hunter-root-frontend-20260329`, HEAD `2f86c71a2f64e0bda0e4ac3252eba762c0e86eeb`, reviewed 2026-11-27. Working-tree source takes precedence over HEAD.

This document makes the reviewed lifecycle behavior explicit without changing runtime code. Named conceptual states below describe control flow where no persisted enum exists. This is static source analysis, not runtime or external-service verification.

## Recipe ingestion and review

[RecipeStatus](../backend/models/schemas.py#L28) enumerates extracted, needs_review, verified and failed, but it is not accompanied by a guarded transition table.

[YouTube ingestion](../backend/routers/ingest.py#L32) follows requested → duplicate_check → fetch/transcript → extract → validate_content → save. Existing video IDs return the existing recipe without re-extraction. No extraction result returns failure without a new saved recipe. Missing ingredients or instructions forces needs_review before persistence. Other ingestion routes repeat similar checks, but not all have identical duplicate or review behavior.

[RecipeUpdate](../backend/models/schemas.py#L130) accepts an optional status. [CRUD update](../backend/db/crud.py#L77) applies supplied fields and commits without checking the previous status. Thus any accepted enum value can replace another; verified is a manual label, not an automatically enforced proof that ingredients/instructions are present. Deletion removes the record rather than moving it into a terminal deleted status.

## Notion export

[Export routes](../backend/routers/recipes.py#L60) check configuration and recipe existence, call the external exporter, then return a page ID or an error. They do not persist an exported lifecycle state on the recipe in this handler. Bulk export counts individual success/failure outcomes; success means at least one export succeeded, not all. Retry/reconciliation must not infer export absence merely because a local status did not change.

## Scope

Reviewed ingestion status decisions, CRUD transitions and Notion orchestration. Provider fetch, transcription and frontend request state remain separate flows. No recipes or external services were changed.

