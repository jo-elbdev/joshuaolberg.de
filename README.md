# Website

Static website, served by GitHub Pages with a custom domain (`CNAME`).

Moved from the Caddy on the Hetzner host in December 2026. The paths are
kept exactly, so existing links keep working:

| URL path | File |
|---|---|
| `/` | `index.html` |
| `/datenschutz.html` | `datenschutz.html` |
| `/james/` | `james/index.html` |
| `/james/datenschutz/` | `james/datenschutz/index.html` |

The files under `/james/` are copies of the root files, as on the old host.
`.nojekyll` makes GitHub Pages serve the files as they are.
