# Usage Rules

This file is the single source of truth for operating the English vault.

## Core Rules

- Capture new material in `10-raw/` first. Do not write directly into `20-wiki/`.
- Keep `20-wiki/` for durable, structured knowledge. Do not use it as a raw excerpt dump.
- Before creating a new wiki page, search for an existing topic page and update it if present.
- Do not turn unsupported interpretations into strong conclusions.
- Keep templates, prompt guidance, and workflow docs under `30-rules/`.

## Directory Map

- `10-raw/articles/`: articles, blog posts, papers, long-form writing
- `10-raw/videos/`: videos, podcasts, interviews, talks
- `10-raw/tools/`: tools, products, repositories, systems
- `10-raw/concepts/`: concept-heavy inputs that do not fit another source shape
- `10-raw/inbox/`: default landing zone for uncategorized material
- `20-wiki/concepts/`: concept pages
- `20-wiki/methods/`: methods, workflows, practices
- `20-wiki/tools/`: tool summaries and system notes
- `20-wiki/projects/`: project-specific knowledge
- `20-wiki/indexes/`: indexes and navigation pages

## Frontmatter

Use these fields on every page:

```yaml
title: ""
status: ""
source: []
updated: YYYY-MM-DD
tags: []
```

Extra fields:

- Raw pages may add `author`, `url`, `captured_from`
- Wiki pages may add `derived_from`, `related`
