# Primary

Marketing site for Primary, an algae biomanufacturing company. The page introduces CRISPR-engineered spirulina pigments, sample ordering, and partnership inquiries.

It is a static site: `index.html`, `style.css`, and `script.js`. Netlify Forms handle the contact and sample-order forms.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080). Form submissions only work after the site is deployed on Netlify.

## Deploy

Connect this repository to [Netlify](https://www.netlify.com/). `netlify.toml` publishes the repository root and there is no build command.

The canonical and social preview URLs in `index.html` point at [https://primary-algae-site.netlify.app/](https://primary-algae-site.netlify.app/). If you attach a custom domain, update the canonical link, `og:url`, `og:image`, and `twitter:image` to that domain.

## License

[MIT](LICENSE). Copyright Elliot Roth.
