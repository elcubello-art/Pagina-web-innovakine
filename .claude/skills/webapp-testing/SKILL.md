---
name: webapp-testing
description: Use this skill when the user wants to test a local web application using automated browser testing. Trigger when the user asks to test a web app, run end-to-end tests, automate browser interactions, or validate UI behavior with Playwright.
---

# Web Application Testing

Python-based framework for testing local web applications using Playwright.

## Core Helper

```bash
# Manage server lifecycle
python scripts/with_server.py [options]
python scripts/with_server.py --help  # Always check options first
```

Use the helper script as a black box — don't read its source to preserve context window.

## Methodology: Reconnaissance → Action

1. Navigate to the application
2. **Wait for `networkidle`** to ensure JavaScript executes
3. Capture screenshots or inspect the rendered DOM
4. Identify appropriate selectors from the rendered state
5. Execute automated actions using discovered selectors

## Critical Warning

> **Do NOT inspect the DOM before waiting for `networkidle` on dynamic apps** — this is the most common cause of automation failures.

## Basic Example

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()

    page.goto("http://localhost:3000")
    page.wait_for_load_state("networkidle")

    # Take screenshot for reconnaissance
    page.screenshot(path="screenshot.png")

    # Inspect DOM after load
    content = page.content()

    # Interact using discovered selectors
    page.click("button[data-testid='submit']")

    browser.close()
```

## Static vs Dynamic Apps

| App Type | Approach |
|----------|----------|
| Static HTML | Can inspect DOM immediately |
| Dynamic (React/Vue/Angular) | Must wait for `networkidle` first |

## Multi-Server Testing

Use `scripts/with_server.py` for scenarios requiring multiple concurrent servers (e.g., backend + frontend simultaneously).
