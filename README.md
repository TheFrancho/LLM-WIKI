# Context Window Wiki

An LLM-maintained research wiki with structured workflows for ingesting, querying, and linting knowledge.

This document can be read by humans or agents to understand this custom LLM Wiki implementation

Agents directives can be found at AGENTS.md and CLAUDE.md files

## Prerequisites

- Python 3.8+
- PyMuPDF: `pip install pymupdf`

## Quick Setup

### 1. Clone or create the project structure

```plaintext
your-project/
├── raw/                       # Place immutable source PDFs here
├── markdown_parsed/           # Extracted text from PDFs
├── wiki/
│   ├── index.md               # Master content catalog
│   ├── log.md                # Append-only operation log
│   └── sources/               # Source summary pages
├── outputs/                  # Generated reports, lint results
├── skills/
│   ├── pdf-parsing.md        # PDF extraction instructions
│   └── markdown-formatting.md # Text cleanup and formatting
├── AGENTS.md                 # This file
└── CLAUDE.md                 # Project-level instructions
```

### 2. Initialize wiki index and log

Create `wiki/index.md`:

```markdown
---
title: Research Wiki Index
type: index
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Research Wiki Index

## Sources

<!-- Entries added on ingest -->
```

Create `wiki/log.md`:

```markdown
---
title: Operation Log
type: log
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Operation Log

<!-- Append-only entries -->
```

## Core Workflows

### Ingest a new source

1. Place PDF in `raw/`
2. Extract text with PyMuPDF:
   ```bash
   python3 << 'EOF'
   import fitz
   doc = fitz.open("raw/your-paper.pdf")
   for page_num, page in enumerate(doc, 1):
       text = page.get_text()
       if text.strip():
           print(f"=== Page {page_num} ===")
           print(text)
   doc.close()
   EOF
   ```
3. Save extracted markdown to `markdown_parsed/your-paper.md`
4. Clean and format using patterns in `skills/markdown-formatting.md`
5. Create `wiki/sources/your-paper.md` summary page
6. Update `wiki/index.md` with new entry
7. Append operation to `wiki/log.md`

### Query the wiki

1. Read `wiki/index.md` to identify relevant pages
2. Read those pages and synthesize an answer
3. Cite sources using `[[wikilinks]]`
4. Create new wiki pages for novel insights

### Lint for consistency

```bash
# Scan for contradictions, orphan pages, missing references
# Save results to outputs/lint-YYYY-MM-DD.md
```

## Page Format

Every wiki page requires YAML frontmatter:

```yaml
---
title: Page Title
type: concept | entity | source-summary | comparison
sources:
  - raw/papers/filename.md
related:
  - "[[related-concept]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
---
```

## Linking Structure

```
raw/[paper].pdf
    ↓ (PyMuPDF extraction)
markdown_parsed/[paper].md  ← Full extracted text
    ↓ (summarization)
wiki/sources/[paper].md    ← Summary page
    ↓
wiki/index.md              ← Master catalog
```

## Directories

| Directory | Purpose |
|-----------|---------|
| `raw/` | Immutable source documents |
| `markdown_parsed/` | Extracted markdown from PDFs |
| `wiki/` | LLM-generated content pages |
| `outputs/` | Generated reports and lint results |
| `skills/` | Specialized task instructions |

## Skills

Load these when the task matches:

- **pdf-parsing** — Convert PDFs to markdown with PyMuPDF
- **markdown-formatting** — Clean and format extracted text