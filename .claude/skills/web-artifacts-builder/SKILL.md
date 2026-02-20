---
name: web-artifacts-builder
description: Use this skill when the user wants to create a sophisticated React/TypeScript web artifact as a self-contained HTML file. Trigger when the user asks for a complex interactive web component, a shareable HTML artifact, or a React app bundled into a single file.
---

# Web Artifacts Builder

Create sophisticated Claude.ai HTML artifacts using React, TypeScript, and shadcn/ui.

## Tech Stack

- React 18 + TypeScript
- Vite or Parcel bundler
- Tailwind CSS
- shadcn/ui (40+ components pre-installed)
- All Radix UI dependencies included

## Workflow

### 1. Initialize
```bash
bash scripts/init-artifact.sh
```

### 2. Develop
Modify the generated code files in the `src/` directory.

### 3. Bundle
```bash
bash scripts/bundle-artifact.sh
```

### 4. Share
The output is a single self-contained HTML file with all assets inlined.

## Design Principles

Avoid what is often referred to as "AI slop":
- No excessive centered layouts
- No purple gradients
- No uniform rounded corners on everything
- No Inter font for everything

Instead, apply intentional design with visual character.

## Bundling Details

The bundle script:
1. Installs dependencies
2. Configures Parcel with path alias support
3. Builds the application
4. Inlines all assets into a single HTML file

## Path Aliases

Pre-configured `@/` alias points to `src/` for clean imports:
```typescript
import { Button } from "@/components/ui/button"
```
