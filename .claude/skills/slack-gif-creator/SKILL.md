---
name: slack-gif-creator
description: Use this skill when the user wants to create animated GIFs, especially for Slack. Trigger when the user asks for an animated GIF, a Slack emoji, or any animated image output.
---

# Slack GIF Creator

Create animated GIFs optimized for Slack using Python and PIL.

## Slack Specifications

| Type | Dimensions | Max Duration |
|------|-----------|--------------|
| Emoji GIF | 128×128 px | 3 seconds |
| Message GIF | 480×480 px | No strict limit |
| Frame rate | 10–30 FPS | — |

## Dependencies

```bash
pip install Pillow imageio numpy
```

## Core Classes

- **GIFBuilder** — assembles frames and handles optimization
- **Validators** — confirms GIFs meet Slack requirements
- **Easing Functions** — creates smooth motion effects

## Animation Patterns

- Bouncing effects
- Pulsing movements
- Rotations
- Fade transitions
- Sliding motions
- Zoom effects
- Particle bursts

## Basic Example

```python
from PIL import Image, ImageDraw
import imageio

frames = []
for i in range(20):
    img = Image.new('RGBA', (128, 128), (255, 255, 255, 0))
    draw = ImageDraw.Draw(img)
    # Draw frame content
    radius = 20 + i * 2
    draw.ellipse([64-radius, 64-radius, 64+radius, 64+radius], fill='blue')
    frames.append(img)

imageio.mimsave('output.gif', frames, fps=15)
```

## Design Philosophy

- Use PIL drawing primitives (circles, polygons, lines, rectangles)
- Aim for polished graphics with thicker lines and visual depth
- Avoid basic placeholder designs

## File Size Optimization

When needed, reduce size via:
- Fewer frames
- Reduced color palette
- Smaller dimensions
- Removing duplicate frames
