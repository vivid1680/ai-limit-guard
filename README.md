# AI Limit Guard 🛡️

A lightweight Chrome extension that helps you track your message usage and estimate token counts on AI chat platforms — so you never get blindsided by a rate limit again.

## What It Does

- **Message Tally:** Counts how many messages you've sent in a rolling 24-hour window and displays a live progress bar in the extension popup.
- **Token HUD:** Injects a subtle, real-time token counter directly below the chat input box so you can see how large your prompt is before you hit send.
- **Fully Local:** All tracking happens inside your browser. No data is ever sent to any external server. Your chats stay private.

## Currently Supported Platforms

| Platform | Status |
|----------|--------|
| 🟢 Google Gemini (gemini.google.com) | ✅ Supported |
| 🔜 Anthropic Claude (claude.ai) | Coming Soon |
| 🔜 OpenAI ChatGPT (chatgpt.com) | Coming Soon |
| 🔜 Perplexity AI | Coming Soon |

## How to Install Locally (Developer Mode)

You do **not** need the Chrome Web Store to use this. Follow these steps:

1. **Download or clone this repository** to your computer.
   ```bash
   git clone https://github.com/vivid1680/ai-limit-guard.git
   ```

2. **Open Chrome** and navigate to `chrome://extensions` in the address bar.

3. **Enable Developer Mode** by toggling the switch in the **top-right corner** of the page.

4. Click **"Load unpacked"** (a button that appears after enabling Developer Mode).

5. **Select the `ai-limit-guard` folder** you cloned/downloaded.

6. The extension is now installed! You'll see the AI Limit Guard icon appear in your browser toolbar.

7. Open **[gemini.google.com](https://gemini.google.com)** and start chatting. The token HUD will appear as you type, and clicking the extension icon shows your usage stats.

## Roadmap

- [x] Gemini support — message tally & token HUD
- [ ] Claude support (5-hour rolling window tracking)
- [ ] ChatGPT support (3-hour rolling window tracking)
- [ ] Configurable daily limit setting in popup
- [ ] Low-usage alert / notification when approaching limit
- [ ] Export usage history as CSV

## Tech Stack

- Pure JavaScript (no frameworks or build tools needed)
- Chrome Extension Manifest V3
- Chrome Storage API for local persistence
- Chrome Alarms API for scheduled cleanup

## License

MIT License — free to use, modify, and distribute.
