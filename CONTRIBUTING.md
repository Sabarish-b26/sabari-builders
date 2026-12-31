# Contributing to Sabari Builders

## Running Locally

No build step is required. Serve the repository root locally:

```bash
python -m http.server 8000
```

## Conventions

- Follow `.editorconfig` defaults (UTF-8, LF, 2 spaces, trailing newline).
- Reuse design tokens in `css/tokens.css` rather than hardcoding colors or spacing.
- Keep business configuration inside `SabariSite.CONFIG` in `js/data.js`, and keep `YOUR_WEB3FORMS_ACCESS_KEY` as a placeholder in `index.html`.
- Preserve `type="button"`, `aria-*` attributes, keyboard navigation (`Escape`, focus return), and `prefers-reduced-motion` support.
- Update `sitemap.xml` and `DEPLOYMENT.md` if adding pages or changing the canonical domain.
