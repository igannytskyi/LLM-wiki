---
name: lint
description: Run a health check on the wiki. Silently fixes minor issues (missing cross-references, broken links, malformed frontmatter) and produces a report of structural problems requiring review.
---

Run a full health check on the wiki.

Spawn the `linter` agent with this task:

> Perform a complete lint pass on the wiki.
>
> Follow all steps in your instructions:
> 1. Read every page in wiki/
> 2. Fix silently: missing cross-references, malformed frontmatter, broken wiki-links
> 3. Report without fixing: contradictions, orphan pages, concepts/entities lacking their own page, data gaps
> 4. Append a lint entry to wiki/log.md
> 5. Produce a structured lint report
>
> Work autonomously.

Report the linter's findings back, including what was fixed and what needs human review.
