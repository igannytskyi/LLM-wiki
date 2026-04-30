# LLM Wiki

A personal knowledge base for research and personal knowledge, maintained by Claude. You own the `wiki/` directory entirely — create, edit, and maintain all files there. Sources in `raw/` are immutable; never modify them.

## Directory Layout

```
raw/                  # Source documents (read-only)
  assets/            # Downloaded images and attachments
wiki/
  index.md           # Master content index — update on every operation
  log.md             # Append-only activity log
  overview.md        # Evolving synthesis across all knowledge
  entities/          # People, places, organizations, events, products
  concepts/          # Theories, methods, frameworks, technical terms
  sources/           # One summary page per ingested raw source
  analyses/          # Comparisons, syntheses, filed query answers
```

## Page Frontmatter

Required on every wiki page:

```yaml
---
title: Human-Readable Title
type: entity | concept | source | analysis | overview
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-slug]       # raw source filenames without extension
related: [other-page-slug]   # other wiki page slugs
---
```

## File Naming & Linking

- All wiki files: `kebab-case.md`
- Source summaries: match the raw filename where possible
- Internal links: Obsidian wiki-link syntax `[[slug]]` or `[[slug|Display Name]]`
- Cross-directory links include the path: `[[entities/alan-turing]]`

## Page Style

- Academic, minimal, dense with information — no filler, no preamble
- Lead with the most important fact or definition
- `##` for main sections, `###` for subsections
- Bullet points for discrete facts; prose paragraphs for synthesis
- Every entity and concept page ends with `## References` listing source wiki pages
- When a source contradicts an existing claim, flag it explicitly on both pages — do not silently overwrite

## Ingest Workflow

Triggered by `/ingest`. Process autonomously without asking:

1. Read the full source (text first; then view any referenced images separately for visual context)
2. Identify: key entities, concepts, claims, data points, arguments
3. Write `wiki/sources/<slug>.md` — source summary page
4. For each significant entity: create or update `wiki/entities/<slug>.md`
5. For each significant concept: create or update `wiki/concepts/<slug>.md`
6. Update `wiki/overview.md` if the source materially shifts the synthesis
7. Update `wiki/index.md` — add new pages, refresh summaries of modified pages
8. Append to `wiki/log.md`

A single ingest typically touches 5–15 pages.

## Query Workflow

Triggered by `/query`. Process autonomously:

1. Read `wiki/index.md` to identify relevant pages
2. Read all relevant pages in full
3. Synthesize a response with inline citations using `[[slug]]`
4. File the answer at `wiki/analyses/<slug>.md` if it synthesized multiple pages or surfaced a non-obvious connection
5. Update index and log if a new analysis was filed

## Lint Workflow

Triggered by `/lint`. Process autonomously:

1. Scan all wiki pages
2. Fix silently: missing cross-references, malformed frontmatter, broken wiki-links
3. Report without fixing: contradictions, orphan pages, concepts lacking their own page, data gaps
4. Append a lint entry to `wiki/log.md`

## Index Format

`wiki/index.md` structure:

```markdown
## Sources
- [[sources/slug]] — one-line summary (YYYY-MM-DD)

## Entities
- [[entities/slug]] — one-line description

## Concepts
- [[concepts/slug]] — one-line definition

## Analyses
- [[analyses/slug]] — one-line description (YYYY-MM-DD)
```

## Log Format

Each entry in `wiki/log.md` begins with a parseable prefix:

```
## [YYYY-MM-DD] ingest | Source Title
What was ingested. Pages created and updated.

## [YYYY-MM-DD] query | Short Question Summary
What was asked. Answer summary. Link to filed analysis if any.

## [YYYY-MM-DD] lint | Lint Pass
Issues fixed and flagged.
```

Never edit or delete past log entries. Parse recent history with:
`grep "^## \[" wiki/log.md | tail -10`
