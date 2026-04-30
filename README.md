# LLM Wiki

A personal knowledge base that grows incrementally as you add sources. Instead of re-deriving answers from raw documents on every query (RAG), Claude builds and maintains a persistent wiki — structured, interlinked markdown files that accumulate knowledge over time.

## How it works

```
You add a source → Claude reads it → extracts entities, concepts, claims
                 → writes/updates 5–15 wiki pages → updates index and log

You ask a question → Claude reads the index → drills into relevant pages
                   → synthesizes a cited answer → optionally files it as an analysis page

You run a lint → Claude scans all pages → fixes minor issues
               → reports contradictions, orphans, gaps
```

The wiki is a compounding artifact. Cross-references are already there. Contradictions are already flagged. Every source you add makes the whole richer.

---

## Directory Structure

```
LLM-wiki/
│
├── CLAUDE.md                    # Wiki schema — read by Claude at the start of every session
├── recreate.md                  # Full prompt to recreate this setup from scratch
├── README.md                    # This file
│
├── raw/                         # Your source documents — read-only, never modified by agents
│   └── assets/                  # Downloaded images and attachments
│
├── wiki/                        # Claude-maintained knowledge base
│   ├── index.md                 # Master catalog of all pages (updated on every operation)
│   ├── log.md                   # Append-only activity log
│   ├── overview.md              # Evolving synthesis across all knowledge
│   ├── entities/                # Pages for people, organizations, places, events, products
│   ├── concepts/                # Pages for theories, methods, frameworks, terms
│   ├── sources/                 # One summary page per ingested raw source
│   └── analyses/                # Comparisons, deep dives, filed query answers
│
└── .claude/
    ├── settings.json            # Permissions: write wiki/, deny write raw/
    ├── agents/
    │   ├── ingester/            # Autonomous ingest pipeline (Opus model)
    │   ├── wiki-query/          # Query and synthesis agent (Opus model)
    │   └── linter/              # Health check agent (Sonnet model)
    └── skills/
        ├── ingest/              # /ingest slash command
        ├── query/               # /query slash command
        └── lint/                # /lint slash command
```

---

## Setup

### Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed and authenticated
- [Obsidian](https://obsidian.md) (recommended viewer — optional but assumed)
- Git

### 1. Open in Claude Code

```bash
cd LLM-wiki
claude
```

Claude will load `CLAUDE.md` automatically and know the full wiki schema.

### 2. Open in Obsidian

Open this directory as your Obsidian vault.

Recommended plugins:
- **Dataview** — queries wiki frontmatter (tags, dates, source counts)
- **Obsidian Web Clipper** — converts web articles to markdown for `raw/`

Recommended settings:
- Files & Links → Attachment folder path → `raw/assets`
- Hotkeys → bind "Download attachments for current file" (saves clipped images locally)

### 3. Git (already initialized)

```bash
git log --oneline   # see history
git add wiki/ && git commit -m "ingest: article title"
```

---

## Usage

### Adding a source

Drop any markdown, PDF, or text file into `raw/`, then ingest it:

```bash
cp ~/Downloads/article.md raw/
/ingest raw/article.md
```

The `ingester` agent will autonomously:
- Read the source (including any images)
- Write a summary page in `wiki/sources/`
- Create or update entity pages in `wiki/entities/`
- Create or update concept pages in `wiki/concepts/`
- Update `wiki/overview.md` if the synthesis shifts
- Update `wiki/index.md` and append to `wiki/log.md`

A single ingest typically touches 5–15 wiki pages.

### Asking a question

```bash
/query What are the main arguments for X?
/query How does concept A relate to concept B?
/query Summarize everything known about entity Y
```

The `wiki-query` agent reads the index, drills into relevant pages, and returns a cited answer. If the answer synthesized multiple pages or surfaced a non-obvious connection, it is automatically filed at `wiki/analyses/` for future reference.

### Health checking the wiki

Run occasionally as the wiki grows:

```bash
/lint
```

The `linter` agent will:
- **Fix silently:** missing cross-references, malformed frontmatter, broken wiki-links
- **Report for review:** contradictions between pages, orphan pages, concepts mentioned on many pages but lacking their own page, unsourced claims worth investigating

### Browsing recent activity

```bash
grep "^## \[" wiki/log.md | tail -10
```

---

## Wiki Page Format

Every wiki page has YAML frontmatter (compatible with Obsidian Dataview):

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

Internal links use Obsidian wiki-link syntax: `[[slug]]` or `[[slug|Display Name]]`.

All files use `kebab-case.md` naming.

---

## Agents

| Agent | Model | Role |
|---|---|---|
| `ingester` | Opus | Reads a source, writes and updates all related wiki pages |
| `wiki-query` | Opus | Reads the index, synthesizes a cited answer, optionally files it |
| `linter` | Sonnet | Scans the wiki, fixes minor issues, reports structural problems |

Agents are defined in `.claude/agents/` and spawned automatically by the slash commands. They run fully autonomously — no clarifying questions.

---

## Slash Commands

| Command | Description |
|---|---|
| `/ingest <path>` | Ingest a source from `raw/` into the wiki |
| `/query <question>` | Ask a question against the wiki |
| `/lint` | Run a health check on the wiki |

---

## Tips

- **Obsidian Graph View** shows the wiki's link structure — hubs are well-covered topics, isolated nodes are orphans worth fixing.
- **Obsidian Web Clipper** (browser extension) converts web articles to markdown — clip directly into `raw/`.
- Good answers are worth saving. The `/query` agent files analyses automatically; you can also ask Claude to write a specific analysis page from any conversation.
- The wiki is a git repo. Use branches to experiment with major reorganizations, and the log to understand what changed and when.
- Later, if the wiki grows large, add [qmd](https://github.com/tobi/qmd) for hybrid BM25/vector search over the pages. It has a Claude Code MCP server mode.

---

## Recreating This Setup

The full setup can be recreated from scratch using the prompt in [recreate.md](recreate.md).
