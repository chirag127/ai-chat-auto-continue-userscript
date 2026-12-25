---
type: Architecture
description: How the userscript finds and clicks the Continue button.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
reviewed: {by: chirag127, at: 2026-12-25}
status: current
---

# Architecture

- One IIFE in `ai-chat-auto-continue.user.js`, run at `document-idle`.
- Matches chatgpt.com, chat.openai.com, claude.ai, gemini.google.com.
- A `MutationObserver` on `document.body` (childList, subtree) calls `schedule`.
- `schedule` debounces with a single 500 ms timer, then calls `tryClick`.
- `tryClick` skips when disabled or within the 3 s cooldown.
- `findContinueButton` scans `button, [role="button"]` for text matching `CONTINUE_TEXT`, not disabled, with nonzero size.
- State: `enabled:<host>` via `GM_getValue`/`GM_setValue`, default true.
- Menu: `GM_registerMenuCommand` toggles the flag and reloads the page.
