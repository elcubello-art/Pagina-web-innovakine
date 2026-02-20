---
name: theme-factory
description: Use this skill when the user wants to apply a visual theme to an artifact, document, slide deck, or web page. Trigger when the user asks to style something, apply a color scheme, choose a theme, or make something look more professional or cohesive.
---

# Theme Factory

Apply professional, cohesive visual themes to slides, documents, and web pages.

## Available Themes

| Theme | Best For |
|-------|----------|
| Ocean Depths | Tech, data, professional |
| Sunset Boulevard | Creative, warm, energetic |
| Forest Canopy | Nature, wellness, calm |
| Modern Minimalist | Corporate, clean, neutral |
| Golden Hour | Luxury, editorial, premium |
| Arctic Frost | Clean, cool, scientific |
| Desert Rose | Warm, earthy, lifestyle |
| Tech Innovation | Startup, dark mode, futuristic |
| Botanical Garden | Organic, fresh, natural |
| Midnight Galaxy | Dark, dramatic, creative |

## Application Process

1. Display the theme showcase so the user can visualize options
2. Request explicit theme selection
3. Apply chosen theme's colors and fonts throughout the entire artifact

## Custom Theme Creation

When existing themes don't fit:
1. User describes their preferences
2. Generate a new theme with appropriate colors and font pairings
3. Show a review step before applying

## Theme Specification

Each theme includes:
- Full hex color codes (primary, secondary, accent, background, text)
- Font pairings (heading + body)
- Application guidelines

Theme specs are stored in the `themes/` directory.

## Quality Standards

- Apply theme consistently to ALL elements
- Never mix theme colors arbitrarily
- Ensure sufficient contrast for accessibility (WCAG AA minimum)
