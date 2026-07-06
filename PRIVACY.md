# Privacy Policy — AI Chat to Markdown

**Last updated: July 2026**

## Overview

AI Chat to Markdown ("the Extension") is a browser extension that exports conversations from supported AI chat websites (DeepSeek, ChatGPT, and Gemini) to local Markdown files. We are committed to protecting your privacy.

## Data Collection

**This extension does not collect any user data.**

Specifically, the Extension:

- ✅ Does **not** collect personally identifiable information
- ✅ Does **not** collect health, financial, or authentication information
- ✅ Does **not** read, store, or transmit your chat conversations to any server
- ✅ Does **not** track your browsing history or web activity
- ✅ Does **not** use cookies or any remote analytics service
- ✅ Does **not** communicate with any external server or third-party service

## How the Extension Works

All processing happens entirely **locally within your browser**:

1. When you click the export button, the Extension reads the visible DOM content of the current AI chat page.
2. It formats the conversation text into a Markdown file in memory.
3. It saves the file directly to your device using the browser's built-in download API.

No data ever leaves your device.

## Permissions Used

| Permission | Reason |
|---|---|
| `downloads` | Required to save the exported `.md` file to your local device |
| Access to `chat.deepseek.com`, `chatgpt.com`, `chat.openai.com`, and `gemini.google.com` | Required to read the chat conversation from the supported pages |

## Third Parties

This extension does not share any data with third parties. It has no dependencies on external services, APIs, or analytics platforms.

## Changes to This Policy

If this policy changes, the updated version will be published in this repository with a revised date.

## Contact

If you have any questions, please open an issue in this GitHub repository.
