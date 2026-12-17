# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Code Architecture

This is a Chrome extension that detects and flags clickbait videos on YouTube.

- `manifest.json`: Defines the extension's permissions, background scripts, content scripts, and popup.
- `background.js`: A service worker that runs in the background. It queues video URLs sent by the content script and calls the Gemini API for each one, waiting 1.5 seconds between calls. The prompt contains only the video's URL and asks Gemini to judge the video from its transcript. See [Known limitation](#known-limitation).
- `content.js`: Injected into YouTube pages. It finds video links, sends their URLs to `background.js` for analysis, and adds a "Suspected Clickbait" ribbon to videos that score 80 or higher. Hovering over the ribbon shows Gemini's reasoning.
- `popup.html`/`popup.js`: The extension's popup, which allows the user to enter their Gemini API key.

### Known limitation

The extension does not fetch or send a transcript, title or thumbnail. Gemini receives the URL as plain text in the prompt, so nothing in this code guarantees that the score is based on the video's actual content. Treat the ribbon as a suggestion, not a verified result.

## Common Commands

There are no build, linting, or testing commands in this project. To test the extension, you need to load it into Chrome as an unpacked extension.

To do this:

1.  Open Chrome and navigate to `chrome://extensions`.
2.  Enable "Developer mode".
3.  Click "Load unpacked".
4.  Select the directory containing this codebase.
