# STACKA

A responsive, purple-themed browser toolkit designed for GitHub Pages.

## Included tools
- Prompt Builder (creates reusable prompts; it is not a live AI model)
- Word Counter
- Text Case Converter
- JSON Formatter / Minifier
- Base64 Encoder / Decoder
- Password Generator (uses the browser's cryptographic random generator)
- URL Encoder / Decoder
- Quick Notes (saved in local browser storage)

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a new GitHub repository named `stacka` (or any name you prefer).
2. Upload `index.html`, `style.css`, `app.js`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages URL shown in the Pages settings.

## Important
This is a frontend-only project. The tools listed above work in the browser without a backend or API key. The Prompt Builder prepares prompts but does not call an AI service. Live AI chat, AI writing, and image generation require a secure backend/API integration. Never place a private API key in public GitHub Pages JavaScript.
