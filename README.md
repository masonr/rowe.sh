# rowe.sh

My personal site — career highlights, open-source projects, and interests.

Built with [Astro](https://astro.build), hosted on GitHub Pages.

## Develop

```sh
npm install
npm run dev    # local dev server
npm run build  # output to dist/
```

## Deploy

Pushes to `main` build and deploy via `.github/workflows/deploy.yml`.
Custom domain is set by `public/CNAME` (`rowe.sh`); DNS A records point to
GitHub Pages (185.199.108.153–185.199.111.153) with HTTPS enforced.
