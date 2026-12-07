# Site maintenance

- This is a standalone static birthday site, not a framework app.
- Preserve the user's original Photos library and all other sibling projects.
- Serve locally: `python3 -m http.server 8765`.
- Browser checks: `node check.cjs` (uses the host-installed Playwright; no production dependency).
- Deploy only this directory to `TimEpico/yanusik-25`, branch `main`, GitHub Pages root `/`.
- Do not upload `design/` or QA artifacts. Keep personal photos free of EXIF metadata.
