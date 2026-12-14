# junchengyang.com

Static site, served by Cloudflare from the `main` branch.

| Path | What |
|---|---|
| `*.html` | Pages (index, publications, news, students, teaching, service, open-source, faq) |
| `partials/` | `header.html` and `footer.html`, loaded into every page by `assets/js/main.js` |
| `assets/css/`, `assets/js/`, `assets/img/` | Stylesheet, script, and images used by the pages |
| `papers/` | Paper PDFs, named `<venue><yy>-<short-name>.pdf`, e.g. `nsdi24-sieve.pdf`; preprints use `arxiv<yy>-` or `preprint<yy>-` |
| `slides/` | Talk slides, named like the paper they go with |
| `files/` | CV |
| `photos/` | Personal photos, not linked from any page |
| `_redirects` | Old URLs (before the December 2026 reorganization) redirected to their new paths; add a line here when moving a file that others may link to |
