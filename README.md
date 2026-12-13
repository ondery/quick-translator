# Quick Translator

A lightweight Chrome extension (Manifest V3) that translates selected text in place as you browse, including long selections, using Google Translate.

[![Add to Chrome](https://img.shields.io/badge/Chrome_Web_Store-Add_to_Chrome-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/dbjnmhbclhbbkmkligjbgmcegocgchoa)

The store listing name is **Quick Translator**. Chrome shows it as **Hızlı Çevirmen** to Turkish users.

## Features

- Translate a selection from a pop-up bubble, the toolbar popup, or the right-click context menu
- Translate the whole page with one click
- Long selections are split into chunks and translated seamlessly
- Text-to-speech for translations (offscreen document, with Web Speech API fallback)
- Configurable primary language and pop-up behaviour on the options page
- UI localized into 12 languages (`_locales/`)
- Optional, opt-out, privacy-friendly usage analytics (GA4 Measurement Protocol); disabled unless configured

## Install from Chrome Web Store

This is the recommended way to install the extension.

1. Open the [Quick Translator listing](https://chromewebstore.google.com/detail/dbjnmhbclhbbkmkligjbgmcegocgchoa).
2. Click **Add to Chrome**.
3. Confirm the installation.
4. Pin it from the puzzle-piece menu in the toolbar.
5. Select text on any page to translate it.

The toolbar popup includes **Extension Options**. On that page, set **My primary language** (the language selections are translated into). The default is Turkish. Pop-up behaviour can be changed there too.

## Install from source (developer mode)

1. Clone this repository.
2. Copy `lib/analytics-config.example.js` to `lib/analytics-config.js`.
   Leave the placeholders as they are to keep analytics fully disabled, or enter your own GA4 Measurement ID and API secret.
3. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select the project folder.

## Project structure

| Path | Purpose |
|---|---|
| `manifest.json` | Extension manifest (MV3) |
| `background.js` | Service worker: translation requests, context menus, TTS orchestration |
| `content.js` | In-page selection bubble and inline translations |
| `popup.*` | Toolbar popup UI |
| `options.*` | Options page |
| `offscreen.*` | Offscreen document for audio playback |
| `lib/` | Shared helpers (chunking, languages, analytics) |
| `_locales/` | Translated UI strings |

## Permissions

`activeTab`, `contextMenus`, `storage`, `offscreen`, `scripting`, plus host access to `translate.googleapis.com` (translation and speech) and `www.google-analytics.com` (optional analytics).

## Tech stack

Plain JavaScript, HTML and CSS; Chrome Extensions Manifest V3. No build step.