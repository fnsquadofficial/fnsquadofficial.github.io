# FN Squad — Previous Website Archive

> **Superseded by FN Squad V2.** All four leaders agreed to use [V2](https://fnsquadofficial.github.io/v2/) as the sole official website, confirmed on 17 November 2026.
>
> **Current source:** https://github.com/fnsquadofficial/v2
>
> This repository preserves the previous website. Its news, policies and server details may be outdated. Make current website updates in V2. The implementation notes below describe this historical version.

## Archive maintenance (December 2026)

- Each archive page's canonical and `og:url` point to its V2 twin, so search engines and link previews treat V2 as the current version. The archive sitemap was removed.
- `robots.txt` here is the only one crawlers read for the whole `fnsquadofficial.github.io` domain, and it advertises the V2 sitemap. **Keep this repository and that file**, even as an archive.
- `404.html` catches old links at the domain root and sends people to V2. Missing pages under `/v2/` use V2's own 404 page.
- The deploy publishes only the website: `README.md`, `docs/` and `.github/` stay on GitHub. It also fails if a webhook, token or private key appears in the files.

Static site for GitHub Pages. No build step, no third-party scripts.

## Brand system
Derived from the two logos in `assets/`:
- **FN Squad (main):** light grey `#d9d9d9` FN on black `#000000`. This sets the dark theme (background, text and primary buttons).
- **FN SMP:** graphite `#313131` FN with grey `#7d7d7d` SMP on `#f2f2f2`. This sets the light theme.
Colour tokens live at the top of `styles.css` (`:root` for light, `:root[data-theme="dark"]` for dark). Headlines use a Helvetica/Arial stack, close to the logo lettering. There is no warm accent colour.

`theme-color` values: `#f2f2f2` (light) and `#000000` (dark). They are set in each page head, in `app.js` and in `site.webmanifest`.

## Pages
- `index.html` Home. `freakynews.html` demo feed, labels, tips. `fn-smp.html` server details, joining, rules. `community.html` rules, safety, reporting, strikes (handbook Parts 0 to 9).

## Configure (`site-config.js`)
`whatsappChannelUrl`, `discordInviteUrl`, `minecraftServerAddress`, `minecraftEdition`, `minecraftVersion`. Empty values show "coming soon".

## Assets
`fn-squad-logo.webp` (hero), `fn-mark-128.webp` (header and footer mark), `fn-icon-192/512.png` (app icons), `og-fn-squad.png` and `og-fn-smp.png` (1200x630 social previews), `fn-smp-logo-*.webp`.

## Deploy
Push to `main`. Settings > Pages > Source = GitHub Actions. After deploying, reinstall the home-screen app so the new icon and colours load.

## Not published
Staff codenames and the team (handbook 10.3), internal case procedures, unconfirmed server details. Per handbook 10.1 the Creative Director approves brand assets, so confirm the new logo with Prometheus. The affiliation disclaimer in the footer is marked [DECIDE] (9.5).
