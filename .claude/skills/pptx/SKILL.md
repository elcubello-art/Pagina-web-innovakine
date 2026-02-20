---
name: pptx
description: Use this skill whenever the user wants to create, edit, or extract content from a PowerPoint presentation. Trigger when the user mentions a .pptx file, asks for a "deck," "slides," or "presentation," or wants to produce any slide-based output.
---

# PPTX Presentation Skill

Handle all .pptx-related tasks: creating presentations, extracting content, editing slides, and combining files.

## Design Principles

### Color
- Pick a bold, content-informed color palette specific to the topic
- One color should dominate 60–70% visually
- Avoid generic corporate color schemes

### Slides
- Every slide needs visual elements — text-only slides are forgettable
- Lead with the key message, support with visuals
- Maintain consistent visual hierarchy throughout

## Key Tools

```bash
# Extract text from .pptx
python -m markitdown presentation.pptx

# Visual overview (thumbnails)
python thumbnail.py presentation.pptx

# Convert slides to images for inspection
pdftoppm -png -r 150 presentation.pdf slide
```

## QA Process

Treat QA as a **bug hunt, not a confirmation step**:
- Use subagents for visual inspection
- Check for overlapping elements
- Verify no text overflow
- Validate contrast ratios
- Confirm alignment across slides
- Test on different screen sizes

## Common Patterns with python-pptx

```python
from pptx import Presentation
from pptx.util import Inches, Pt

prs = Presentation()
slide_layout = prs.slide_layouts[1]
slide = prs.slides.add_slide(slide_layout)

title = slide.shapes.title
title.text = "Slide Title"

prs.save('output.pptx')
```

## Quality Standards

- Every slide has a clear visual hierarchy
- Consistent fonts throughout (max 2 font families)
- Color usage is intentional and content-informed
- Zero overlapping elements or text overflow
