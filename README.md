# DJLabs Website

Static website for DJLabs — embedded firmware, industrial electronics repair and automation.

Built with Jekyll, deployed to GitHub Pages.

## Development

```bash
bundle install
bundle exec jekyll serve
```

Site available at `http://localhost:4000`.

## Structure

- `_layouts/` — Page templates (default, page, post, service, industry)
- `_includes/` — Reusable components (head, header, footer, cta, etc.)
- `_data/` — Structured data (navigation, company)
- `_services/` — Service detail pages (collection)
- `_industries/` — Industry detail pages (collection)
- `_authors/` — Author profiles (collection)
- `_posts/` — Blog posts
- `assets/` — CSS (SCSS) and self-hosted Barlow fonts (OFL)
- `blog/` — Blog listing and category/tag pages

## Languages

Polish is the default and lives at `/` (`*-pl.md`). English lives under `/en/` (`*.md`). `redirects/` forwards the old `/pl/` addresses.

## Deployment

Push to `main` branch. GitHub Pages builds and deploys automatically.
