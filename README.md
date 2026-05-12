# SEO Audit GitHub Action

> Run a free automated SEO audit on your website directly from GitHub Actions.

Built by [AppBrewers](https://appbrewers.com) — we build web apps and SaaS platforms in 2–4 weeks.

## Usage

```yaml
name: SEO Audit
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: appbrewers/seo-audit-action@v1
        with:
          url: 'https://yourwebsite.com'
          fail-on-error: 'false'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Website URL to audit |
| `fail-on-error` | ❌ | `false` | Fail workflow if critical issues found |

## Outputs

| Output | Description |
|--------|-------------|
| `score` | Overall SEO score (0-100) |
| `issues` | Number of issues found |
| `report` | Path to generated report |

## What It Checks

- Meta tags (title, description, Open Graph)
- Headings structure (H1-H6)
- Mobile responsiveness
- Page speed and Core Web Vitals
- Broken links
- Image alt tags
- SSL certificate

## Full SEO Audit

For a comprehensive manual audit, visit:

<div align="center">
  <a href="https://appbrewers.com/seo-audit-tool">
    <img src="https://appbrewers.com/api/badge.svg?url=appbrewers.com&score=95" alt="AppBrewers SEO Audit" />
  </a>
</div>

## License

MIT — free for personal and commercial use.

---

**Need a custom web app?** [AppBrewers](https://appbrewers.com) builds production SaaS platforms in 2–4 weeks.

**[Get a free quote →](https://appbrewers.com/get-a-quote)**
