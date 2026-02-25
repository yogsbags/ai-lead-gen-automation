# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

LeadFlow AI is a single-page React + TypeScript app (Vite) exported from Google AI Studio. It uses Gemini AI for ICP generation and prospect discovery, and optionally Bright Data for LinkedIn enrichment. There is no backend server or database — all API calls are made from the browser client.

### Running the dev server

```
npm run dev
```

Starts Vite on `http://localhost:3000` (host `0.0.0.0`). See `package.json` for available scripts (`dev`, `build`, `preview`).

### Environment variables

Create `.env.local` in the project root (Vite reads it at startup via `loadEnv`):

- `GEMINI_API_KEY` (required) — Google Gemini API key. Without it, the ICP generator returns hardcoded mock data and prospect search returns empty results.
- `BRIGHTDATA_API_KEY` (optional) — Bright Data datasets API key. Enrichment silently no-ops without it.

**Important:** Vite injects these at build/serve time via `define` in `vite.config.ts`. You must restart the dev server after changing `.env.local`.

### Gotchas

- The original Google AI Studio export was missing `<script type="module" src="/index.tsx"></script>` in `index.html`. This was added to make the Vite entry point work. Without it the app renders a blank page.
- Tailwind CSS and Font Awesome are loaded from CDNs (`cdn.tailwindcss.com`, `cdnjs.cloudflare.com`), so internet access is required even in dev mode.
- The `index.html` contains an import map pointing to `esm.sh` CDN URLs. In dev mode Vite resolves local `node_modules` instead, but the import map is still present in the HTML.
- No lint or test scripts are defined in `package.json`. Use `npx tsc --noEmit` for type checking and `npm run build` to verify the production build.
- The build produces a single large JS chunk (>500 KB); the Vite warning about chunk size is expected.
