# KLVibe Guide

Weekly "What's on in KL" guides for [klvibe.com](https://klvibe.com), built as a plain static site for GitHub Pages.

- Articles live in `posts/*.json` (one file per week).
- `python3 build.py` writes the site into `docs/` (no packages needed).
- GitHub Pages serves `docs/` from the `main` branch.

Each build makes article pages with schema.org BlogPosting and Event data, a Markdown copy of every article,
`feed.xml` (RSS), `sitemap.xml`, `robots.txt`, `llms.txt` and `llms-full.txt`, so search engines and AI assistants can read and cite the guides.

See `WEEKLY-RUN.md` for how the Monday article is made.
