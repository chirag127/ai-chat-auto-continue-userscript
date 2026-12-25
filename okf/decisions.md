---
type: Reference
description: Design decisions evident in the userscript code.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
reviewed: {by: chirag127, at: 2026-12-25}
status: current
---

# Decisions

- Text matching over CSS selectors, to survive class-name churn (code comment).
- 500 ms debounce lets the DOM settle before clicking.
- Global 3 s cooldown per tab prevents runaway click loops.
- Per-host toggle; toggling reloads the page instead of re-rendering the menu.
- English-only labels; other locales need a `CONTINUE_TEXT` edit.
