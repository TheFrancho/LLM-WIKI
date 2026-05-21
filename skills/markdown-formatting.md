---
title: Markdown Formatting for PDF Extracted Content
description: Instructions for converting raw PDF-extracted text into well-structured, publication-ready markdown
created: 2026-05-18
updated: 2026-05-18
---

# Markdown Formatting for PDF Extracted Content

## Overview

PDF text extraction often produces poorly formatted markdown with issues like:
- Line breaks mid-sentence
- Jumbled figure descriptions
- Missing proper headings structure
- Improper list formatting
- Garbled special characters

This skill provides patterns and Python code to clean and format extracted content.

## Common Issues and Fixes

### 1. Split Title and Author Block (First Page)

The first page typically has title, authors, affiliations all jumbled together. Parse them into proper sections.

```python
import re

def split_title_authors(text):
    """Split the first page into title, authors, abstract sections."""
    lines = text.split('\n')
    result = []
    in_title = True
    title_lines = []
    author_lines = []
    abstract_lines = []
    section = 'title'

    for line in lines:
        stripped = line.strip()
        if not stripped:
            continue

        # Detect abstract start
        if stripped == 'Abstract' or stripped.startswith('Abstract\n'):
            section = 'abstract'
            abstract_lines.append(stripped.replace('Abstract', '').strip())
        # Detect section headers
        elif re.match(r'^\d+\s+[A-Z]', stripped) or stripped == 'Introduction':
            in_title = False
            section = 'body'
            result.append(line)
        # Collect title lines
        elif in_title and section == 'title':
            if re.match(r'^\d+', stripped):  # Author superscripts
                section = 'authors'
            title_lines.append(stripped)
        # Collect author lines
        elif section == 'authors' and in_title:
            if stripped and not stripped[0].isdigit():
                author_lines.append(stripped)
            else:
                result.append('\n'.join(title_lines))
                result.append('\n'.join(author_lines))
                result.append(line)
                in_title = False
        else:
            result.append(line)

    return '\n'.join(result)
```

### 2. Join Broken Lines (Smart Punctuation Detection)

Only join lines that truly represent broken sentences, not paragraph breaks.

```python
def join_broken_lines(text):
    """Join lines that don't end with paragraph-breaking punctuation."""
    lines = text.split('\n')
    joined = []
    paragraph_enders = '.!?\n\n'  # Double newline = paragraph break

    for line in lines:
        stripped = line.strip()
        if not stripped:
            joined.append('')
            continue

        # If previous line ended with sentence-ending punctuation, start new
        if joined and joined[-1][-1] in '.!?':
            # Check if this line starts with lowercase (likely continuation)
            if stripped[0].islower():
                joined[-1] = joined[-1] + ' ' + stripped
            else:
                joined.append(line)
        elif joined and joined[-1].endswith('---'):
            joined.append(line)
        elif joined:
            joined[-1] = joined[-1] + ' ' + stripped
        else:
            joined.append(line)

    return '\n'.join(joined)
```

### 3. Clean Figure Descriptions

Extract and properly format figure references.

```python
def clean_figures(text):
    """Extract and clean figure references."""
    # Match patterns like "Figure 1: Description"
    text = re.sub(r'\n*Figure\s+(\d+[\.\d]*):\s*', r'\n\n**Figure \1:** ', text)
    # Fix abbreviated fig references
    text = re.sub(r'\bFig\.\s*(\d+[\.\d]*)\b', r'**Fig. \1**', text)
    # Clean up figure descriptions that span multiple lines
    text = re.sub(r'\*\*Figure (\d+):\*\*\s*\n', r'**Figure \1:** ', text)
    return text
```

### 4. Handle Tables

Detect table rows and align properly.

```python
def fix_tables(text):
    """Fix table formatting."""
    lines = text.split('\n')
    result = []
    in_table = False
    table_lines = []

    for line in lines:
        # Detect table rows (contain | separators or significant whitespace)
        if '|' in line or (line.strip() and len(line) > 50 and '  ' in line):
            if not in_table:
                in_table = True
            table_lines.append(line.strip())
        else:
            if in_table and table_lines:
                # Join table rows
                result.append('\n'.join(table_lines))
                table_lines = []
            in_table = False
            result.append(line)

    return '\n'.join(result)
```

### 5. Format Headers

Identify and properly format section headers.

```python
def format_headers(text):
    """Convert potential headers to proper markdown headers."""
    lines = text.split('\n')
    result = []

    for line in lines:
        stripped = line.strip()

        # Skip if already a markdown header
        if stripped.startswith('#'):
            result.append(line)
            continue

        # All caps lines that are short are likely headers
        if stripped.isupper() and 3 < len(stripped) < 100:
            result.append(f'\n## {stripped}\n')
        # Numbered sections like "2.1 Section Name"
        elif re.match(r'^\d+\.\d+\s+[A-Z]', stripped):
            result.append(f'\n### {stripped}\n')
        # Simple numbered like "1 Introduction"
        elif re.match(r'^\d+\s+[A-Z][a-z]+', stripped) and len(stripped) < 80:
            result.append(f'\n## {stripped}\n')
        else:
            result.append(line)

    return '\n'.join(result)
```

### 6. Handle Special Characters

Fix common PDF extraction artifacts.

```python
def clean_special_chars(text):
    """Fix common PDF extraction artifacts."""
    replacements = {
        '—': '---',
        '–': '--',
        '"': '"',
        '"': '"',
        ''': "'",
        ''': "'",
        '•': '·',
        '→': '->',
        '←': '<-',
        '⊢': '|-',
        '∈': 'in',
        '∉': 'not in',
        '≥': '>=',
        '≤': '<=',
    }
    for old, new in replacements.items():
        text = text.replace(old, new)
    # Fix multiple spaces
    text = re.sub(r' +', ' ', text)
    return text
```

## Complete Pipeline

```python
import re

def format_markdown(raw_text):
    """Full pipeline to format PDF-extracted text."""
    # Step 0: Split title/authors/abstract if present
    text = split_title_authors(raw_text)

    # Step 1: Join broken lines
    text = join_broken_lines(text)

    # Step 2: Clean special characters
    text = clean_special_chars(text)

    # Step 3: Clean figures
    text = clean_figures(text)

    # Step 4: Fix tables
    text = fix_tables(text)

    # Step 5: Format headers
    text = format_headers(text)

    # Step 6: Remove page markers (## Page N lines)
    text = re.sub(r'^## Page \d+\s*$\n?', '', text, flags=re.MULTILINE)

    # Step 7: Clean up multiple blank lines
    text = re.sub(r'\n{3,}', '\n\n', text)

    return text.strip()
```

## Manual Cleanup Checklist

After running the pipeline, review and fix:
- [ ] Tables — ensure proper pipe `|` alignment
- [ ] Math equations — escape properly for target format
- [ ] Citations — check format (e.g., `[Yang et al., 2024]`)
- [ ] Links — ensure URLs are properly formatted
- [ ] Code blocks — ensure proper indentation
- [ ] Affiliations — format as separate lines or footnotes
- [ ] First page — ensure title/author/abstract are properly separated

## Output Location

Save formatted markdown to `markdown_parsed/` directory as originally planned.