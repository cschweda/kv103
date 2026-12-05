# KV103 — notes for Claude Code

- **Source of truth:** `docs/design.md`. Read the relevant section before changing behavior; if code and doc disagree, raise it rather than silently picking one.
- **Current phase:** see the Phases table in `docs/design.md` §12. Don't build ahead of the current phase without asking.
- **Stack:** Nuxt 4 (SPA, `ssr: false`), Nuxt UI v4, TypeScript strict, pnpm, Vitest. Static deploy to Netlify; no server routes, no database.
- **Audio engine:** framework-independent TypeScript in `engine/` (no Vue imports); Vue uses it through a thin composable.
- **Record dry, render later:** recordings are dry music/talk stems streamed to OPFS plus an event timeline; all sound profiles and cuts are applied at export (design §7.1, §7.7).
- **Accessibility from day one:** every control focusable with an accessible name and value; keyboard map documented in the README.
- **Verify library APIs** (Nuxt, Nuxt UI, any audio or tag library) against current docs before using them. Ask before adding a dependency.
- **Never commit audio files**; `.gitignore` blocks them. Test with local files only.
- **Commits:** small, clear messages. Do **not** add Claude as a co-author: no `Co-Authored-By` lines and no session trailers.
