# Recreate Prompt

Copy and paste this prompt into Claude Code (or any compatible LLM agent) to recreate this entire LLM Wiki setup from scratch.

---

## Prompt

Please generate a complete Claude Code workflow for the LLM Wiki pattern described below, using the design decisions listed after it. Research the latest Claude Code features and formats before generating any files.

### The LLM Wiki Pattern

A pattern for building personal knowledge bases using LLMs. Instead of RAG (which re-derives answers from raw documents on every query), the LLM incrementally builds and maintains a persistent wiki — a structured, interlinked collection of markdown files. When a new source is added, the LLM reads it, extracts key information, and integrates it into the existing wiki: updating entity pages, revising topic summaries, flagging contradictions. The wiki is a persistent, compounding artifact.

**Three layers:**
- **Raw sources** (`raw/`) — immutable source documents. The LLM reads but never modifies these.
- **The wiki** (`wiki/`) — LLM-maintained markdown files. Summaries, entity pages, concept pages, comparisons, synthesis. The LLM owns this layer entirely.
- **The schema** (`CLAUDE.md`) — instructions that tell the LLM how the wiki is structured and what workflows to follow.

**Three operations:**
- **Ingest** — drop a source in `raw/`, trigger `/ingest`. The LLM reads it, writes a source summary, creates/updates entity and concept pages, updates the overview, index, and log.
- **Query** — ask a question with `/query`. The LLM reads the index, drills into relevant pages, synthesizes a cited answer. Good answers get filed as analysis pages.
- **Lint** — run `/lint` periodically. The LLM health-checks the wiki: fixes missing cross-references, reports contradictions, orphan pages, data gaps.

**Two special files:**
- `wiki/index.md` — content-oriented master catalog. LLM reads this first on every query to find relevant pages.
- `wiki/log.md` — chronological append-only activity log. Parseable: `grep "^## \[" wiki/log.md | tail -10`

### Design Decisions

Generate the setup with these specifications:

1. **Domain:** Research and personal knowledge (mixed use)
2. **Source types:** Mixed — web articles, PDFs, plain text notes, images, transcripts
3. **Markdown viewer:** Obsidian (include YAML frontmatter for Dataview compatibility)
4. **Search:** Start with index file approach; no qmd setup needed yet
5. **Version control:** Git (include `.gitignore`)
6. **Wiki structure:** Hierarchical — `wiki/entities/`, `wiki/concepts/`, `wiki/sources/`, `wiki/analyses/`
7. **Frontmatter:** Yes — fields: title, type, tags, created, updated, sources, related
8. **Output format:** Markdown files only (no Marp or other formats needed)
9. **Agents:** Use specialized subagents (ingester, wiki-query, linter) for each operation
10. **Autonomy:** Fully automated — agents work without asking clarifying questions
11. **Style:** Minimal, clean, academic prose — no filler, lead with information
12. **File naming:** kebab-case.md for all wiki files
13. **Internal links:** Obsidian wiki-link syntax `[[slug]]` and `[[slug|Display Name]]`

### Files to generate

- `CLAUDE.md` — main schema (under 200 lines; covers directory layout, frontmatter schema, naming conventions, ingest/query/lint workflows, index and log formats)
- `.claude/settings.json` — project permissions (allow wiki reads/writes, deny raw writes)
- `.claude/agents/ingester/ingester.md` — ingestion agent (opus model, full tools, step-by-step ingest instructions)
- `.claude/agents/wiki-query/wiki-query.md` — query agent (opus model, read tools, synthesizes answers, files analyses)
- `.claude/agents/linter/linter.md` — linter agent (sonnet model, read+write tools, fix + report)
- `.claude/skills/ingest/SKILL.md` — `/ingest <path>` slash command
- `.claude/skills/query/SKILL.md` — `/query <question>` slash command
- `.claude/skills/lint/SKILL.md` — `/lint` slash command
- `wiki/index.md` — initialized master index
- `wiki/log.md` — initialized activity log
- `wiki/overview.md` — initialized overview page
- `raw/assets/.gitkeep`, `wiki/entities/.gitkeep`, `wiki/concepts/.gitkeep`, `wiki/sources/.gitkeep`, `wiki/analyses/.gitkeep` — directory scaffolding
- `.gitignore` — exclude `.claude/settings.local.json`, `.DS_Store`, Obsidian workspace state
- `recreate.md` — this file (the reusable prompt)

### Usage after setup

```
# Add a source
cp ~/Downloads/article.md raw/
/ingest raw/article.md

# Ask a question
/query What are the main arguments about X?

# Health check
/lint
```

**Obsidian setup:** Point Obsidian's vault at the project root. Set attachment folder to `raw/assets/`. Install Dataview plugin to query frontmatter. Use Graph View to see wiki structure.

**Git:** `git init && git add . && git commit -m "init: wiki scaffold"` after setup.
