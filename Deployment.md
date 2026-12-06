# Deployment

## GitHub Pages workflow

[.github/workflows/static.yml](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/.github/workflows/static.yml) deploys the site to GitHub Pages.

| Item | Value |
| --- | --- |
| Triggers | `push` to `main`, and `workflow_dispatch` (manual run) |
| Build | None |
| Upload | The whole repository (`path: '.'`) via `actions/upload-pages-artifact@v3` |
| Publish | `actions/deploy-pages@v4` to the `github-pages` environment |
| Concurrency | Group `pages`, in-progress runs are not cancelled |

The whole repository is uploaded, so `kss/`, `jsDoc1/`, `jsDoc2/` and `docs/` are reachable on the live site as well.

## Domain

[CNAME](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/CNAME) sets `projekt2.dawidolko.pl`. `robots.txt` and `sitemap.xml` use the same domain.

## .htaccess

[.htaccess](https://github.com/dawidolko/WidgetMart-Project-HTML-CSS-JS/blob/main/.htaccess) holds gzip, cache and security header rules for Apache. GitHub Pages does not read it.

## Environment variables and secrets

None. The OpenWeatherMap key is a variable in `js/api.js`, not an environment variable, so it ships to every visitor's browser. The workflow uses only the built-in `GITHUB_TOKEN` permissions.
