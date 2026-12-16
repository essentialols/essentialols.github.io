---
published: false
---
# AGENTS.md

Guidance for coding agents working in this repository. See [README.md](README.md) for the overview and layout.

## What this is

A Jekyll site published by GitHub Pages from `main` at the domain in `CNAME`. Dependencies come from the `github-pages` gem (`Gemfile`, `Gemfile.lock`). There is no theme, no Node tooling and no JavaScript build: one page layout, a few includes, one SCSS file and the Markdown files in `_pages/`.

## Commands

```bash
bundle install
bundle exec jekyll serve    # http://localhost:4000
bundle exec jekyll build    # output in _site/
```

There is no test suite, linter or CI configuration in the repository; a clean `bundle exec jekyll build` is the available check.

No Ruby version is pinned. `Gemfile` pins no gem versions; `Gemfile.lock` records `github-pages` 227 with Jekyll 3.9.2 and was written by Bundler 1.17.2.

## How a page is assembled

- `_layouts/v3.html` is the only page layout. It is the default for pages (`defaults` in `_config.yml`) and wraps itself in `_layouts/compress.html`, a third-party HTML-compression layout (do not hand-edit it).
- The `<head>` comes from `_includes/seo.html` (title, description, canonical, Open Graph, JSON-LD), a feed link, Google Fonts (Inter and Newsreader, loaded from `fonts.googleapis.com`), the stylesheet `assets/css/v3.css` with a build-time `?v=` query, and `_includes/v3/favicons.html`.
- The homepage (`_pages/about.md`, `v3_home: true`) outputs its content directly and includes `v3/nav.html` itself inside its hero section. Every other page gets `_includes/v3/page-header.html` (nav, title, optional eyebrow, intro, link and facts strip) and its content inside `<main class="v3-main">`.
- `_includes/v3/footer.html` closes every page: email from `author.email`, a link to the contact form at `/services/#contact`, and profile links from `author` in `_config.yml`.
- `assets/css/v3.scss` is a single file with empty front matter and no imports. Colours, font stacks and the mobile breakpoint (`$mobile`, used through the `mobile` mixin) are variables at the top. Site classes are prefixed `v3-`; the contact form also uses `services-form__*` classes. Output is compressed (`sass.style`).

## Front matter the templates read

| Key | Effect |
| --- | --- |
| `permalink` | Every page sets its own. |
| `title` | Header `<h1>`, `og:title`, and `<title>` as "title \| site title" when `browser_title` is absent. |
| `browser_title` | Full `<title>` text. |
| `description` | Meta and Open Graph description; falls back to `excerpt`, then the site `description`. |
| `v3_home` | Homepage mode: no page header, body class `v3--home`. |
| `v3_title` | Overrides `title` in the header (no page sets it at present). |
| `v3_intro` | Paragraph under the header title. |
| `v3_eyebrow`, `v3_back_url`, `v3_back_label` | Label above the title with an optional back link (case studies). |
| `v3_header_link` (`label`, `url`) | Link under the header (Academia: CV download). |
| `v3_facts` (list of `label`, `value`) | Facts strip under the header; the grid is three columns. |
| `v3_section` | Marks the nav item with that title as active (case studies use `"Work"`). |
| `service_offerings` (list of `name`, `description`) | Emits a `ProfessionalService` JSON-LD block (`_pages/services.md`). |
| `sitemap: false` | Keeps a page out of `sitemap.xml` (404 and contact-sent). |
| `redirect_from` | Redirect stubs via `jekyll-redirect-from` (homepage: `/about/`, `/about.html`). |

## Conventions

- Page content lives in `_pages/` as `.md` files with front matter. The bodies are mostly hand-written HTML using the `v3-` classes; Markdown is used only inside elements marked `markdown="1"` (Academia and the case studies). Each body supplies its own `<div class="v3-wrap">`.
- Keep the front matter (`permalink`, `title`, `browser_title`, `description`, `excerpt`) in step with the visible copy.
- Links inside page bodies are root-relative (`/work/`, `/files/...`, `/images/...`). Includes build absolute URLs from `url` and `baseurl` through `_includes/base_path`.
- Navigation is the `v3` list in `_data/navigation.yml`, read by `_includes/v3/nav.html`. Entries whose URL contains `mailto:` or `.pdf` are used as written; all others are prefixed with the base path.
- Structured data has two sources: the `social` block in `_config.yml` (a `Person` JSON-LD block on every page) and `service_offerings` in `_pages/services.md`. The services list repeats what the page body says, so change both together.
- When changing page titles or positioning, update the page metadata, the structured data in `_config.yml` and the on-page text together. Some copy is repeated across files: the consulting summary sentence is both on the homepage card (`_pages/about.md`) and in `v3_intro` of `_pages/services.md`, and the case-study titles and summaries appear on the homepage cards, in `_pages/work.md` and in the "Next case study" links.
- The share image and JSON-LD image are `og_image` and `author.avatar` in `_config.yml`, resolved under `images/`.

## External services

- Contact form: `_pages/services.md` contains a form that posts to Splitforms (`https://splitforms.com/api/submit`) with an access key in a hidden field, a honeypot checkbox, and an inline script that submits the fields as JSON and reports the result in place. The key is part of the published page; do not replace, remove or copy it elsewhere.
- Fonts are fetched from Google Fonts at page load.
- `jekyll-sitemap` and `jekyll-feed` generate `sitemap.xml` (referenced from `robots.txt`) and `feed.xml` (linked in the layout head).

## Gotchas

- Jekyll does not reload `_config.yml` while serving; restart the server after editing it.
- Do not rename the underscore-prefixed directories (`_pages`, `_data`, `_includes`, `_layouts`). `_pages` and `files` are explicitly listed under `include` in `_config.yml`.
- `_includes/base_path` uses `url` from `_config.yml`, which is the production domain. HTML written by a plain `bundle exec jekyll build` therefore points its stylesheet, icons, nav and canonical links at the live site; use `bundle exec jekyll serve` to preview changes.
- HTML compression is skipped in the `development` environment (`compress_html.ignore.envs`) and applied in any other, so locally served HTML is not byte-identical to production output.
- `Gemfile.lock` is out of step with `Gemfile`: it lists `hawkins` as a dependency, which `Gemfile` does not declare. Bundler may rewrite the lockfile on `bundle install`; do not commit lockfile changes as a side effect of other work.
- This file starts with front matter (`published: false`) so that Jekyll does not publish it. `exclude` in `_config.yml` covers `README`, `LICENSE` and `Gemfile` but has no entry for `AGENTS.md`, and Jekyll otherwise treats a root-level Markdown file as site content. Keep the front matter unless an `exclude` entry is added.
- `files/Ingmar_Sturm_CV.pdf` is generated from a private source repository (see `.gitignore`); do not edit it here.
- `_site/`, `.bundle/`, `vendor/`, `courses/` and `cv-source/` are ignored by Git; `courses` and `cv-source` are also excluded from the build. Do not commit them.
- Keep `Gemfile.lock` committed.
- `_data/ui-text.yml` is left over from the original theme. Only its `page` label is read (`_includes/seo.html`, for paginated titles), and the site has no pagination.
- `_pages/contact-sent.md` (`/contact-sent/`) exists, but nothing in the repository links to it; the form script shows its confirmation in place.
- The homepage hero image tag in `_pages/about.md` carries fixed `width` and `height` attributes; update them if `images/portrait-teal.jpg` is replaced.
- The tracked files total about 1 MB, while the repository on GitHub is far larger because of its history. A shallow clone is enough.

## Do not do without the owner

- `main` is production: pushing to it publishes the site. Work on a branch.
- Do not change `CNAME`, the form endpoint or its access key, and do not submit the live form as a test.
- The page copy, the CV and the figures quoted in them are the owner's public statements about their own work. Change wording, numbers or claims only when asked, and never add new ones.
