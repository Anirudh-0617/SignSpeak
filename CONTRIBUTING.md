# Contributing to SignSpeak

SignSpeak is real-time ASL fingerspelling and word-sign recognition in the browser: camera input becomes an editable transcript using MediaPipe hand tracking and trained ML models, with a practice mode and sentence builder.

## Development setup

```bash
npm install
npm run dev        # Vite dev server
```

Copy `.env.example` to `.env` for local values. Never commit a real `.env` or API keys.

## Checks before opening a PR

```bash
npm run lint       # oxlint
npm run golden     # golden-file check for recognizer tools
npm run build      # tsc -b && vite build
```

Run `npm run format` (Prettier) on files you touch.

## Privacy and accessibility

- Camera frames are processed in the browser; do not add code that uploads video or frames to a server.
- Keep the UI usable without sound, and test keyboard navigation for interactive controls.
- Model changes (`ml/`, `public/models`) should state training data, expected accuracy impact, and how you verified them.

## Pull requests

- One logical change per PR, with manual-test notes (browser, webcam, model version).
- Keep large binary/model updates separate from code changes where possible.
- See `HANDOFF.md` and `CLAUDE.md` for project context before large refactors.
