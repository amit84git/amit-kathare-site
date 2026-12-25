# Amit K Kathare — Personal Consulting Portfolio

## Current implementation

The site remains a static HTML/CSS/JavaScript site. It uses:

- `index.html` for the complete responsive portfolio
- `photo.jpg` for the existing portrait asset
- `robots.txt` and `sitemap.xml` for search engine discovery
- No build step, package dependencies or recurring hosting services

The contact form uses `mailto:` to prepare an email in the visitor's mail application. Static hosting cannot provide server-side validation or spam protection; production-grade form delivery will require a hosted form service or a small serverless endpoint.

## Deployment

1. Validate `index.html`, `photo.jpg`, `robots.txt` and `sitemap.xml`.
2. Deploy the repository root to the existing HTTPS static host.
3. Confirm `https://gleambyaa.in/`, `/robots.txt` and `/sitemap.xml`.
4. Use the previous commit or the session backup as the rollback point.

## Content maintenance

- Update professional experience and claims in `index.html`.
- Keep case-study labels accurate: reference architecture, professional experience, internal initiative or personal proof-of-concept.
- Do not add customer names, testimonials or metrics without verification.