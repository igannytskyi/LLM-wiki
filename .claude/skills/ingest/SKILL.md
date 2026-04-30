---
name: ingest
description: Ingest a source document into the wiki. Extracts entities and concepts, writes summary and related pages, updates index and log. Fully autonomous.
argument-hint: <path/to/raw/source.md>
---

Ingest the source file at: `$ARGUMENTS`

Spawn the `ingester` agent with this task:

> Ingest the source file at `$ARGUMENTS`.
>
> Follow all steps in your instructions:
> 1. Read the source fully, including any referenced images
> 2. Extract entities, concepts, claims, and data points
> 3. Write a source summary page at wiki/sources/
> 4. Create or update entity pages in wiki/entities/
> 5. Create or update concept pages in wiki/concepts/
> 6. Update wiki/overview.md if the source shifts the synthesis
> 7. Update wiki/index.md with all new and modified pages
> 8. Append an ingest entry to wiki/log.md
>
> Work autonomously. Do not ask clarifying questions.

When the ingester finishes, report: how many pages were created, how many were updated, and any contradictions with existing wiki content that were flagged.
