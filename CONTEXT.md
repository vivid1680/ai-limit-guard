# AI Limit Guard — Project Context

> This file exists so that any AI IDE (including Antigravity) can immediately understand the full background, design decisions, and current state of this project without needing prior conversation history.

---

## 1. The Problem We Are Solving

AI chat platforms like Google Gemini, Anthropic Claude, and OpenAI ChatGPT impose usage limits on users (e.g., message caps per hour or per day). The platforms deliberately hide these limits until the user suddenly hits a wall and sees a message like:

> *"You have reached your limit. Please try again after 4:00 PM."*

This is frustrating and disruptive, especially in the middle of important work. There is no built-in way to see how many messages you have left or how large your current prompt is in tokens.

---

## 2. What This Extension Does

**AI Limit Guard** is a Chrome browser extension (Manifest V3) that solves this problem with two core features:

### Feature A — The Message Tally (Usage Tracker)
- Detects every time the user sends a message on a supported AI platform.
- Saves a timestamp of each send event to Chrome's local storage.
- Maintains a rolling window tally (e.g., last 24 hours for Gemini).
- Displays the count and a color-coded progress bar in the extension popup.

### Feature B — The Token HUD
- Injects a subtle, real-time token counter directly below the chat input box on the AI platform's webpage.
- As the user types, the token count updates live using a simple heuristic formula:
  `estimatedTokens = Math.round(words * 1.33)`
- Helps users know if their prompt is getting too long before sending.

---

## 3. Architecture & How It Works (The Pipeline)

The extension has four moving parts:

| Part | File | Job |
|------|------|-----|
| **Manifest** | `manifest.json` | Introduces the extension to Chrome, declares permissions, registers scripts |
| **Content Script (The Spy)** | `content/gemini.js` | Runs inside the Gemini webpage, detects send button clicks, injects the Token HUD |
| **Background Script (The Brain)** | `background.js` | Runs as a service worker, receives events from the content script, manages storage and tally |
| **Popup (The Dashboard)** | `popup/popup.html` + `popup.js` + `popup.css` | The UI the user sees when clicking the extension icon — shows usage stats and progress |

### Data Flow
```
User types → Content Script updates Token HUD (live)
User hits Send → Content Script fires event → Background Script logs timestamp
User clicks extension icon → Popup reads storage → Displays message count + progress bar
```

---

## 4. Technical Decisions Made

- **Manifest V3:** Using the latest Chrome extension standard (not the deprecated V2).
- **No external libraries or build tools:** Pure vanilla JavaScript only. No npm, no webpack, no React. This keeps it lightweight and easy to load unpacked.
- **Client-side only:** All tracking is done locally in the browser. No data ever leaves the user's machine. No backend server, no API keys needed.
- **MutationObserver pattern:** Gemini is a React app, so its DOM loads dynamically. We use MutationObserver to safely wait for elements (like the Send button and textarea) to appear before attaching listeners.
- **Rolling window cleanup:** Instead of resetting at a fixed clock time (which would be wrong for each user), we store raw timestamps and filter out any older than the window duration (24h for Gemini).
- **CSS prefix:** All injected DOM elements use the `aig-` class prefix to avoid clashing with the host website's styles.

---

## 5. Supported Platforms & Limits

| Platform | URL | Window | Est. Limit | Status |
|----------|-----|--------|------------|--------|
| Google Gemini | gemini.google.com | 24 hours | ~100 messages | ✅ In Progress |
| Anthropic Claude | claude.ai | 5 hours | ~45 messages | 🔜 Planned |
| OpenAI ChatGPT | chatgpt.com | 3 hours | ~40 messages | 🔜 Planned |

---

## 6. File Structure

```
ai-limit-guard/
├── manifest.json          ← Extension ID card (Manifest V3)
├── background.js          ← Service worker / brain (storage, tally)
├── CONTEXT.md             ← THIS FILE — full project context
├── README.md              ← User-facing documentation
├── TESTING.md             ← Manual test checklist (created in Prompt 7)
├── .gitignore
├── content/
│   └── gemini.js          ← Content script injected into gemini.google.com
├── popup/
│   ├── popup.html         ← Popup UI structure
│   ├── popup.css          ← Popup styling (dark theme, progress bar)
│   └── popup.js           ← Popup logic (reads storage, updates UI)
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

---

## 7. Current Project State

| Step | Status | Git Commit |
|------|--------|------------|
| GitHub repo created | ✅ Done | `chore: initial project setup` |
| .gitignore + README.md | ✅ Done | `chore: initial project setup` |
| manifest.json + skeleton files | ⏳ Next | — |
| Send button detection (gemini.js) | ⏳ Pending | — |
| Storage & rolling tally (background.js) | ⏳ Pending | — |
| Token HUD injection (gemini.js) | ⏳ Pending | — |
| Popup dashboard (popup.*) | ⏳ Pending | — |
| Icons + final polish | ⏳ Pending | — |

---

## 8. Build Prompts (Execute In Order)

The project is built using a series of sequential prompts. Each prompt ends with a GitHub push. **Do not skip prompts or run them out of order.**

- **Prompt 2:** Extension skeleton & manifest.json setup
- **Prompt 3:** Send button detection & message passing (the Tripwire)
- **Prompt 4:** Chrome storage & rolling 24h tally (the Brain)
- **Prompt 5:** Live token counter HUD injected into Gemini UI
- **Prompt 6:** Popup dashboard with usage display and progress bar
- **Prompt 7:** Icons, error handling, testing doc, and v0.1.0 tag

---

## 9. Key Rules for This Project

1. **Always use Manifest V3** — not V2.
2. **No npm packages or external libraries** — vanilla JS only.
3. **Always use MutationObserver** when targeting elements on Gemini (it's a React SPA).
4. **Prefix all injected DOM elements with `aig-`** to avoid style conflicts.
5. **Commit and push to GitHub after every prompt** with the exact commit message specified.
6. **Do not hardcode user data** — always read from and write to `chrome.storage.local`.
7. **Keep the popup width at 320px** and use a dark theme.
