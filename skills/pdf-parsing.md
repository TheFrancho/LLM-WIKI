---
title: PDF Parsing with PyMuPDF
description: Instructions for converting PDF documents to markdown using PyMuPDF (fitz)
created: 2026-05-18
updated: 2026-05-18
---

# PDF Parsing with PyMuPDF

## Overview

Use PyMuPDF (aka `fitz`) to extract text content from PDF files and convert them to markdown format for wiki ingestion.

## Installation

PyMuPDF is already installed. If needed: `pip install pymupdf`

## Basic Usage

### Python Script Template

```python
import fitz
import sys

def pdf_to_markdown(pdf_path, output_path=None):
    """Convert PDF to markdown text."""
    doc = fitz.open(pdf_path)

    markdown_lines = []
    for page_num, page in enumerate(doc, 1):
        text = page.get_text()
        if text.strip():
            markdown_lines.append(f"## Page {page_num}\n")
            markdown_lines.append(text)
            markdown_lines.append("\n---\n")

    full_text = "\n".join(markdown_lines)

    if output_path:
        with open(output_path, 'w', encoding='utf-8') as f:
            f.write(full_text)
        print(f"Saved to {output_path}")
    else:
        print(full_text)

    doc.close()
    return full_text

if __name__ == "__main__":
    pdf_path = sys.argv[1]
    output_path = sys.argv[2] if len(sys.argv) > 2 else None
    pdf_to_markdown(pdf_path, output_path)
```

### Command Line Usage

Run via bash tool:

```bash
python3 << 'EOF'
import fitz
import sys

pdf_path = "/path/to/document.pdf"
doc = fitz.open(pdf_path)

for page_num, page in enumerate(doc, 1):
    text = page.get_text()
    if text.strip():
        print(f"=== Page {page_num} ===")
        print(text)

doc.close()
EOF
```

## Key PyMuPDF Functions

| Function | Description |
|----------|-------------|
| `fitz.open(pdf_path)` | Open PDF document |
| `len(doc)` | Get page count |
| `page.get_text()` | Extract text from page |
| `page.get_text("blocks")` | Extract as blocks with coordinates |
| `page.get_text("dict")` | Extract with detailed formatting info |
| `doc.metadata` | Get PDF metadata (title, author, etc.) |

## Workflow

1. Read PDF using Read tool (confirms it can be opened)
2. Extract text with PyMuPDF via Bash tool
3. Process and discuss content with user
4. Create wiki page from extracted content

## Output Location

Extracted markdown text can be saved to `raw/text/[original-name].md` for reference, but source remains immutable in `raw/`.