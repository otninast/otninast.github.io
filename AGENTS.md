# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static GitHub Pages portfolio site** (`otninast.github.io`). It contains only pre-built assets (HTML, CSS, JS) — there is no source code, no `package.json`, no build system, no test framework, and no lint configuration.

### Running the site locally

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser. All four navigation tabs (PROFILE, SKILLS, OUTPUTS, CONTACT) should render correctly.

### Key caveats

- **No build step**: The site is pre-compiled Vue.js 2 + Vuetify output. There is nothing to build, lint, or test.
- **No dependency installation**: No `package.json`, `requirements.txt`, or other manifest exists.
- **Contact form**: The CONTACT section POSTs to an external AWS API Gateway endpoint; this will not work locally without the backend being available.
- **External fonts**: Google Fonts (Roboto, Material Icons) are loaded from CDN; the site degrades gracefully without internet access.
