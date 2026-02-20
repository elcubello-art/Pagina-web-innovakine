---
name: docx
description: Use this skill whenever the user wants to read, create, or edit a .docx (Word) file. Trigger when the user mentions a .docx file, asks to create a Word document, edit a document, or produce any .docx output.
---

# DOCX Processing Guide

Handle Word document creation, reading, and editing using pandoc and XML manipulation.

## Core Operations

- **Reading**: Extract text and structure from existing .docx files
- **Creating**: Generate new .docx files from scratch or from markdown
- **Editing**: Modify existing documents preserving formatting

## Key Tools

- **pandoc**: Convert between formats including markdown → .docx
- **python-docx**: Programmatic document creation and editing
- **XML manipulation**: Direct manipulation of .docx internals when needed

## Critical Rules

- **Never use Unicode bullets** — use proper list styles instead
- **Set page size explicitly**: US Letter (8.5"×11") or A4 (210mm×297mm)
- **DXA units**: Word uses DXA (twentieths of a point) for measurements
- **Heading hierarchy**: Use proper heading levels for TOC generation
- **XML schema compliance**: Always validate against OOXML schema

## Common Patterns

```python
from docx import Document

# Read
doc = Document('input.docx')
for para in doc.paragraphs:
    print(para.text)

# Create
doc = Document()
doc.add_heading('Title', 0)
doc.add_paragraph('Body text here.')
doc.save('output.docx')
```

## Table Formatting

- Set explicit column widths in DXA units
- Use `table.style` for consistent table appearance
- Never leave cells with undefined borders in formal documents
