---
name: query
description: Ask a question against the wiki. Reads relevant pages and synthesizes an answer. Files the answer as an analysis page if it's worth preserving.
argument-hint: <your question>
---

Answer this question from the wiki: $ARGUMENTS

Spawn the `wiki-query` agent with this task:

> Answer this question from the wiki: $ARGUMENTS
>
> Follow all steps in your instructions:
> 1. Read wiki/index.md to identify relevant pages
> 2. Read all relevant pages in full
> 3. Synthesize a precise, cited answer using [[wiki-link]] notation
> 4. File the answer at wiki/analyses/ if it synthesized multiple pages or surfaced a non-obvious connection
> 5. Update wiki/index.md and wiki/log.md if a new analysis page was created
>
> Work autonomously. Note explicitly if the wiki lacks sufficient coverage to answer well.

Report the answer back, with a note on any new analysis page created and any gaps in wiki coverage.
