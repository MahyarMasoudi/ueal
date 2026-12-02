# Updating the lab website

This guide is for the Urban Ecology & Analytics Lab site. Read it before each change.

The site is built with Hugo and the Hugo Blox theme. It is published with GitHub Pages at
https://ueal.ca/ (custom domain; the old address https://mahyarmasoudi.github.io/ueal/ redirects there). Every push to `main` rebuilds and publishes the site.
Check the **Actions** tab after each push.

## Rules for this repository

- The repository is **public**. Never add private data, unpublished results, student records,
  passwords or keys.
- Ask for consent before adding a photo of a person.
- Compress every image. Keep the whole site under 1 GB.
- Use Canadian English and short, plain sentences.
- Edit only the files a change needs.

## Where things live

All site files are in `hugo-site/`.

| What | Where |
|---|---|
| Menu, site title, footer credit and marker switches | `hugo.yaml` |
| Homepage intro, mission, Lab Culture, sponsors | `data/home.yaml` |
| Team members (one folder each) | `content/authors/<name>/_index.md` |
| Lab leader bio | `content/bio/_index.md` |
| Research themes | `content/research/_index.md` |
| Publications (one folder each) | `content/publication/<slug>/index.md` |
| Teaching | `content/teaching/_index.md` |
| Research opportunities | `content/opportunities/_index.md` |
| News items (one folder each) | `content/news/<slug>/index.md` |
| Blog posts | `content/blog/<slug>/index.md` |
| Contact | `content/contact/_index.md` |
| Photos of people | `static/images/team/` |
| News photos | `static/images/news/` |
| Logos | `static/images/logos/` |
| PDFs | `static/files/` |
| Styles | `assets/css/custom.css` |

Never rename a folder once the site is live. The folder name is the page address.

## Add a publication

1. Make a folder: `content/publication/<short-title-with-hyphens>/`.
2. Add `index.md`:

```yaml
---
title: "Paper title"
date: 2026-01-10          # year matters; day sets order within a year
authors: ["M. Masoudi", "A. Coauthor"]
publication_types: ["journal_article"]   # or "software", "report", "data"
publication: "Journal Name, Vol(Issue), Pages"
doi: "10.xxxx/xxxxx"
links:
  - name: Publisher's Version
    url: "https://doi.org/10.xxxx/xxxxx"
tags: ["urban heat"]
---
```

3. To add a PDF, put it in `static/files/` and add a link with `url: "files/name.pdf"`.
   Do not start the address with `/`. Only post a PDF if the licence allows it.

## Add or update a team member

1. Make a folder: `content/authors/<first-last>/`.
2. Add `_index.md` with `title`, `role`, `user_groups` (`["Current Lab Members"]` or
   `["Former Lab Members"]`), `weight` (sort order), and optional `email`, `links` and `photo`.
3. Current members show MUN emails only. Personal emails show only for graduated members.
4. To move someone to former members, change `user_groups` and `role`.

## Add a photo

1. Get the person's consent first.
2. Use a lowercase file name with hyphens, such as `jane-doe.jpg`.
3. Resize and compress it. For example: `convert in.jpg -resize 720x720^ -gravity center -extent 720x720 -strip -quality 80 jane-doe.jpg`.
   Keep portraits under 150 KB.
4. Put it in `static/images/team/` and set `photo: "images/team/jane-doe.jpg"`.
5. Add `photo_alt:` with a short factual description.

## Add a news item

Make `content/news/<slug>/index.md`:

```yaml
---
title: "Short headline"
date: 2026-12-01
tags: ["Lab"]            # Lab, Media, Outreach or Knowledge mobilization
---
One or two short paragraphs.
```

If only the year is known, add `date_display: "2026"`.

## Preview before publishing

From `hugo-site/`:

```
npm ci
hugo server
```

Open http://localhost:1313/. Hugo 0.148.2 extended or newer is needed.

## Things the build uses

- Theme: Hugo Blox `blox-tailwind` v0.10.0, vendored in `hugo-site/_vendor/`. Keep `_vendor/` and `go.sum` committed.
- Search: Pagefind, built after Hugo in the GitHub Actions workflow.
- Footer credit is off (`params.mysite.credit: false`). The invisible marker is on (`params.mysite.discovery: true`).
