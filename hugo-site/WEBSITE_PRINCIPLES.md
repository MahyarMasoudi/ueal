# Website principles (for future maintenance)

- One Hugo site in `hugo-site/`, Hugo Blox `blox-tailwind` v0.10.0 vendored in `_vendor/`. Hugo 0.148.2 extended or newer.
- The site is published at https://ueal.ca/ (custom domain set in the repository's Settings > Pages). Use `relURL` with no leading slash for every internal link, so links work at any base path.
- All style overrides are in `assets/css/custom.css`, loaded by `layouts/_partials/hooks/head-end/custom.html`. Light mode only.
- Overrides of theme partials go in `layouts/_partials/` (not `partials/`).
- The Team page is the `authors` section (not a taxonomy). Members are folders with `_index.md`.
- Publications are folders in `content/publication/`. Scholarly metadata (citation_* tags and JSON-LD) comes from `layouts/_partials/scholarly_metadata.html`.
- The `pending` shortcode marks text that must still be copied word for word from the old Wix site. No page may go live with a `pending` block in it.
- Do not paraphrase the owner's text. Fix only typos, or ask.
- The repository is public: no private data, unpublished results or student records.
