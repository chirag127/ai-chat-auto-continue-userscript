> Maintained in [chirag127/ai-chat-auto-continue-userscript](https://github.com/chirag127/ai-chat-auto-continue-userscript). [Install](https://raw.githubusercontent.com/chirag127/ai-chat-auto-continue-userscript/main/ai-chat-auto-continue.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# ai-chat-auto-continue

Userscript that auto-clicks the **Continue** button on AI chat sites when a response is truncated by output-token limits. Long generations finish unattended.

## Supported sites

- ChatGPT (`chatgpt.com`, `chat.openai.com`)
- Claude (`claude.ai`)
- Gemini (`gemini.google.com`)

## How it works

A `MutationObserver` on `document.body` scans for a visible, enabled button whose text matches `/^(continue|continue generating|keep going)$/i`. When found, it clicks after a 500 ms settle delay. A 3 s cooldown between clicks prevents runaway loops if a site re-renders the button rapidly.

Text-based matching (not CSS selectors) survives class-name churn across UI redesigns.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey / ScriptCat).
2. Click → **[install](https://raw.githubusercontent.com/chirag127/ai-chat-auto-continue-userscript/main/ai-chat-auto-continue.user.js)**

## Toggle per-site

Open the Tampermonkey menu on any supported site → click **Auto-continue: ON (host) — click to toggle**. The setting is stored per hostname via `GM_setValue` and persists across reloads.

## Known limitations

- **Text-locale dependent.** The regex matches English button labels. If your UI is in another language, edit `CONTINUE_TEXT` in the script.
- **Runs forever.** No stop condition beyond "no Continue button visible." If a site ever shows a permanent Continue button that isn't a truncation prompt, disable per-site via the menu.
- **Cooldown is global.** The 3 s cooldown applies across the whole tab, not per-conversation.

## Run and test

There is no build step and no package manifest. The script is a single file.

- Syntax check: `node --check ai-chat-auto-continue.user.js` (prints nothing on success).
- Manual test: install it, open a supported site, and trigger a long response.

## Configuration

Constants at the top of the script: `CLICK_DELAY_MS` (500), `COOLDOWN_MS` (3000), `CONTINUE_TEXT` (button label regex).

## Project layout

- `ai-chat-auto-continue.user.js` - the userscript.
- `okf/` - knowledge bundle (architecture, commands, decisions).
- `LICENSE` - MIT.

## License

MIT.

## Review history

- 2026-12-25 — Reviewed `ai-chat-auto-continue.user.js`, `LICENSE`, `okf/*`, `README.md`, `AGENTS.md` (issue chirag127/ai-chat-auto-continue-userscript#2). All current; no changes required.

## Install badge

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/ai-chat-auto-continue-userscript/main/ai-chat-auto-continue.user.js)
