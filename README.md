# PDF417 Code Decoder

A small browser-based PDF417 barcode decoder demo built around a single HTML page (`barcode-decoder.html`). It uses a local Scanbot Web SDK package (see `package.json`) for barcode decoding.

## Quick overview

- Project type: single-page HTML demo with optional Node tooling
- Primary file: `barcode-decoder.html`
- Package manager file: `package.json` (contains a local dependency: `scanbot-web-sdk-7.0.0.tgz`)

## Contract (what this repo provides)

- Input: camera image or image file loaded by the demo UI in `barcode-decoder.html`
- Output: decoded PDF417 barcode data displayed in the page (and logged to the console)
- Error modes: missing SDK bundle, browser file/permission restrictions, or unsupported image input

## Requirements

- A modern browser (Chrome, Edge, Firefox). For camera access use HTTPS or localhost.
- Node.js and npm if you want to run a local dev server or install dependencies (optional).
- The local Scanbot SDK package referenced in `package.json` (`scanbot-web-sdk-7.0.0.tgz`) must be present if you want to install dependencies.

## How to run (recommended)

Because many browsers restrict module/streaming/permission behavior for local files, run a small HTTP server from the project directory and open the demo in a browser.

Using Python (no install required):

```bash
# from project root
python3 -m http.server 8000
# then open http://localhost:8000/barcode-decoder.html
```

Using Node (http-server):

```bash
# install once
npx http-server -c-1 . -p 8000
# then open http://localhost:8000/barcode-decoder.html
```

If you prefer to install dependencies first (optional):

```bash
npm install
# NOTE: `package.json` references a local file dependency `scanbot-web-sdk-7.0.0.tgz` — ensure
# that file exists alongside the project or adjust `package.json` to point to a valid package.
```

## Project structure

- `barcode-decoder.html` — main demo page (open in browser)
- `package.json` — dependency manifest (currently references a local SDK archive)

Add other files as needed (assets, source modules).

## Development notes

- If the demo fails to access camera or load modules when opened with `file://`, start a local HTTP server (see above).
- If `npm install` fails because the SDK tgz is missing, provide the correct SDK package or update `package.json` to use a hosted package.
- To add convenience scripts, consider adding a `start` script to `package.json`:

```json
"scripts": {
  "start": "npx http-server -c-1 . -p 8000"
}
```

## Troubleshooting

- Blank page / JS errors in console: open DevTools (F12) and check console for stack traces. Missing files show 404 in Network tab.
- Camera permission denied: ensure you're running on `localhost` or `https` and grant camera permission when prompted.
- SDK errors: confirm `scanbot-web-sdk-7.0.0.tgz` is present or that the SDK path used by the HTML is valid.

## Contributing

Small, focused contributions are welcome. Please:

1. Fork the repository.
2. Create a branch named `feature/<short-desc>` or `fix/<short-desc>`.
3. Open a PR with a short description and reproduction steps.

If you plan to commit the SDK tgz into the repository, consider whether you want to track it in Git (it can be large). If you prefer the SDK kept out of git history, store it externally and document the acquisition steps here.

## License

This file uses a placeholder license notice. Replace with your project license (for example, MIT) if desired.

---

If you'd like, I can also:

- add a `start` script to `package.json`,
- or include a tiny `server` dev dependency and npm script,
- or add a sample `index.html` that wires the SDK. Tell me which and I'll implement it.

Assumptions:

- I assumed this is a small demo project and the SDK archive is intentionally kept next to the repo. If you want the README to target a published SDK package instead, tell me the package name/version and I will update the instructions.
