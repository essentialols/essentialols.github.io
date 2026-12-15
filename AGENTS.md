# AGENTS.md

Guidance for coding agents working in this repository. See [README.md](README.md) for the overview and layout.

## What this is

A Jekyll site published by GitHub Pages from `main` at the domain in `CNAME`. Dependencies come from the `github-pages` gem (`Gemfile`, `Gemfile.lock`).

## Commands

```bash
bundle install
bundle exec jekyll serve    # http://localhost:4000
bundle exec jekyll build    # output in _site/
```

There is no test suite, linter or CI configuration in the repository; a clean `bundle exec jekyll build` is the available check.

## Conventions

- Page content lives in `_pages/` as Markdown with front matter (`permalink`, `title`, `browser_title`, `description`, `excerpt`). Keep the front matter in step with the visible copy.
- Every page uses the `v3` layout (`_layouts/v3.html`, set as the default for pages in `_config.yml`), with partials in `_includes/v3/` and the single stylesheet `assets/css/v3.scss`.
- Navigation is the `v3` list in `_data/navigation.yml`, read by `_includes/v3/nav.html`.
- When changing page titles or positioning, update the page metadata, the structured data in `_config.yml` and the on-page text together.

## Gotchas

- Jekyll does not reload `_config.yml` while serving; restart the server after editing it.
- Do not rename the underscore-prefixed directories (`_pages`, `_data`, `_includes`, `_layouts`). `_pages` and `files` are explicitly listed under `include` in `_config.yml`.
- `files/Ingmar_Sturm_CV.pdf` is generated from a private source repository (see `.gitignore`); do not edit it here.
- `_site/`, `.bundle/`, `vendor/`, `courses/` and `cv-source/` are ignored by Git; `courses` and `cv-source` are also excluded from the build. Do not commit them.
- Keep `Gemfile.lock` committed.
- `main` is production: pushing to it publishes the site. Work on a branch.
