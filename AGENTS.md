# Research Wiki: Context Window Research

## Project Structure

- `raw/` — Immutable source documents. Never modify files here.
- `markdown_parsed/` — Extracted markdown from PDFs for reference. Link from index when full content needed.
- `wiki/` — LLM-generated and maintained markdown pages.
- `wiki/index.md` — Master content catalog. Update on every operation.
- `wiki/log.md` — Append-only operation log.
- `outputs/` — Generated reports, presentations, lint results.

For a brand new project, if this structure is not found, create the required folders and files proposed in this document

## Page Types and Conventions

Every wiki page must have YAML frontmatter:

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

### Naming

- Filenames: kebab-case matching the concept (e.g., attention-mechanism.md)
- Cross-references: use [[wikilinks]] for all internal links
- Source references: always link back to raw/ file paths

## Workflows

### Skills

- `skills/` — Specialized instructions for specific tasks (e.g., PDF parsing with PyMuPDF)
- Load skills using the skill tool when task matches skill description

### Ingest

1. Read the source document in raw/
2. Extract text from PDF using PyMuPDF (see skills/pdf-parsing.md)
3. Save extracted markdown to `markdown_parsed/[source-name].md`
4. Format the extracted markdown using markdown-formatting skill (see skills/markdown-formatting.md)
5. Discuss key takeaways with the user
6. Create wiki/sources/[source-name].md summary (link to markdown_parsed for full content)
7. Update or create concept/entity pages as needed
8. Update wiki/index.md with new entries
9. Append to wiki/log.md

### Query

1. Read wiki/index.md to identify relevant pages
2. Read those pages and synthesize an answer
3. Cite sources using [[wikilinks]]
4. If the answer is novel and valuable:
   - Create a new wiki page (concept or entity type)
   - Update wiki/index.md with the new entry
   - Append operation to wiki/log.md

### Lint

1. Scan all wiki pages for contradictions
2. Identify orphan pages (no incoming links)
3. Flag missing concepts referenced but not created
4. Find stale claims superseded by newer sources
5. Save results to outputs/lint-YYYY-MM-DD.md

## Linking Structure

Each source document flows through three layers with explicit linking:

```
raw/[paper].pdf
    ↓ (PyMuPDF extraction)
markdown_parsed/[paper].md  ← Full extracted text, linked from wiki/sources
    ↓ (summarization)
wiki/sources/[paper].md    ← Summary page with frontmatter sources: pointing to raw/
    ↓
wiki/index.md              ← Master catalog linking to markdown_parsed for full text
```

**Source summary pages** (`wiki/sources/*.md`):
- Frontmatter `sources:` field points to `raw/` file path (immutable source)
- Body links to `[[markdown_parsed/paper-name.md]]` for full extracted content

**Index entries** (`wiki/index.md`):
- Each source entry includes: Title, type, and link to full extracted text via `[[markdown_parsed/...]]`

## New Project Setup

To initialize this structure in a brand new project:

```plaintext
new-project/
├── raw/                       # Place immutable source PDFs here
├── markdown_parsed/           # Empty - extracted text from PDFs
├── wiki/
│   ├── index.md               # Create from template below
│   ├── log.md                # Create from template below
│   └── sources/               # Empty - source summaries created on ingest
├── outputs/                  # Empty - lint results, reports
├── skills/
│   ├── pdf-parsing.md        # Copy from skills/pdf-parsing.md
│   └── markdown-formatting.md # Copy from skills/markdown-formatting.md
├── AGENTS.md                 # Copy from AGENTS.md
└── CLAUDE.md                 # Copy from CLAUDE.md
```

**wiki/index.md template**:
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

**wiki/log.md template**:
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
