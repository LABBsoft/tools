# Web Tools Repo

Single-file browser tools built following Simon Willison's patterns:
https://simonwillison.net/2025/Dec/10/html-tools/

## Principles

- **Single file** — each tool is one self-contained `.html` file
- **No build steps** — vanilla JavaScript only, no React or compilation
- **No server** — everything runs in the browser; no backend required
- **CDN dependencies** — load libraries from CDN (jsDelivr, unpkg, cdnjs)
- **Small** — aim for a few hundred lines per tool
- **State in URLs** — use query params or fragments for shareable state
- **localStorage** for secrets or large state that doesn't belong in URLs

## Adding a Tool

1. Create a new `.html` file (e.g., `my-tool.html`)
2. Inline all CSS and JS — no separate files
3. Add an entry to `index.html`
4. Commit with the LLM prompt/transcript in the commit message

## Prompting Tips

- Always say "No React" in prompts
- Prototype in Claude Artifacts first, then refine here
- Record the full prompt in the git commit message

## Hosting

Intended for GitHub Pages.
