# DiQi Tech website — GitHub Pages mirror

This repository holds only the published static files, copied from
`dist/` of [DiQiTech-AI/diqitech-ai-web](https://github.com/DiQiTech-AI/diqitech-ai-web).

## Rules

- The source repository is the single place to edit. Do not make changes
  in this mirror.
- `.nojekyll` and `CNAME` (containing `diqitech.ai`) are mirror-only
  files and must be preserved.
- `preview.html` and `scripts/` are not published here.

## Local preview

From the root of this mirror:

```bash
python3 -m http.server 4173
```

Then open <http://127.0.0.1:4173>.