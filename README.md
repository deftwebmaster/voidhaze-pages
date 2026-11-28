# voidhaze

[voidhaze.com](https://voidhaze.com/) is a static collection of browser tools, games, projects, and downloadable scripts.

- `/games/` has 12 browser games.
- `/tools/` has 30 browser utilities and links to four ManicWebmaster tools.
- `/projects/` has experiments, fan projects, and Minecraft utilities.
- `/shed/` has Script Shed product pages and downloadable PHP packages. Those packages run on your own PHP host.

## Deploy

Cloudflare Pages publishes the `main` branch from the repository root (`.`). Leave the framework preset and build command empty. The site requires no build step or dependencies. The canonical domain is `https://voidhaze.com/`. Cloudflare redirects `www.voidhaze.com` to the same path and query on the apex.

## Local preview

From the repository root, run `python3 -m http.server 8766 --bind 127.0.0.1` and open `http://127.0.0.1:8766/`. Root-relative URLs need a local web server. Cloudflare Pages provides the production 404 response.

## Saved data

Browser storage and installed PWAs belong to their original hostname. Use in-app export and import where available to transfer saves or settings, and reinstall PWAs from the new hostname.
