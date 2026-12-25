# ai-chat-auto-continue

A single-file userscript. It clicks the **Continue** button on ChatGPT,
Claude and Gemini when a response is cut off by output-token limits.

- Source: `ai-chat-auto-continue.user.js` (one IIFE, runs at `document-idle`).
- Published as `chirag127/ai-chat-auto-continue-userscript`.
- Registered in the userscripts collection (`chirag127/userscripts`) as a
  submodule under `scripts/ai-chat-auto-continue/`.
- License: MIT.

## Commands

There is no `package.json`, build step, test suite or CI in this repo.

- Syntax check (build/lint stand-in):

  ```
  node --check ai-chat-auto-continue.user.js
  ```

  Healthy output: nothing, exit code 0.

- Manual test: install the script in Tampermonkey, Violentmonkey or
  ScriptCat, open a supported site, and trigger a long response.
- Collection checks (metadata validation, tests, catalog build) run from the
  parent collection repo with `pnpm run lint` and `pnpm run build`.

## Constraints

- Keep the script a single file with a valid `==UserScript==` header. Bump
  `@version` on every user-visible change; `@updateURL` and `@downloadURL`
  point at `main`.
- Match buttons by text (`CONTINUE_TEXT`), not CSS selectors, so the script
  survives class-name churn.
- No floating launchers or on-page panels. The only UI is the userscript
  manager menu entry (`GM_registerMenuCommand`), which toggles the per-host
  flag `enabled:<host>`.
- Keep the 500 ms debounce (`CLICK_DELAY_MS`) and 3 s cooldown
  (`COOLDOWN_MS`) unless a change is requested; they prevent click loops.
- Keep it free: no paid service or API key.
- Commit and push changes here first, then update the gitlink in the
  collection repo.

## Knowledge

Durable notes live in `okf/index.md` (OKF v0.3): architecture, commands and
design decisions.

## Review history

- 2026-12-25 — Reviewed all files flagged in issue chirag127/ai-chat-auto-continue-userscript#2 (`ai-chat-auto-continue.user.js`, `LICENSE`, `okf/*`, `README.md`, `AGENTS.md`). All files current; no changes required. Review markers added to each okf file.
