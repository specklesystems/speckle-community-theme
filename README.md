# Speckle Community theme

Discourse theme for speckle.community that matches frontend-3 (speckle-server-internal/packages/frontend-3):
Inter, Nuxt UI tokens (neutral: zinc, primary: blue), flat dashboard chrome.

Installed on the forum as theme **#12 "Speckle"**, from this repo (`main`). Site default since 10 Nov 2026.

## Layout

| Path | What |
| --- | --- |
| `common/color_definitions.scss` | `--sp-*` tokens, light/dark via `dark-light-choose` (per colour scheme) |
| `about.json` | Speckle Light / Speckle Dark colour schemes; theme assets (icon sprite, `sp-forum-mark` for the sign-in interstitial) |
| `common/footer.html` | "Other ways to log in" block for the sign-in interstitial; `hidden` on every other page |
| `scss/` | One `sp-`prefixed partial per surface: base, controls, header, sidebar, layout, topic-list, categories, topic, cooked, composer, overlays, user, admin, responsive |
| `javascripts/` | Header "Open Speckle" button, `speckle-full-bleed` body class |
| `settings.yml` | App button label/URL, full-bleed layout toggle |

Partials must keep the `sp-` prefix: Discourse resolves theme `@import`s against core stylesheets too, so `@import "admin"` silently pulled in core's admin CSS (~1,200 duplicate rules) instead of ours.

Two size systems: UI chrome is px at frontend-3 sizes, so it holds steady whatever the reader's text-size preference; copy is rem on Discourse's own text-size scale (Normal = 16px root), so readers can enlarge it. At Normal, copy reads ~10% larger than frontend-3 (forum feedback, Nov 2026): topic titles 16px, excerpts and descriptions 14px, post body 16px.

Light and dark are the same rules: every colour is a `--sp-*` token resolved per scheme in `color_definitions.scss`, mirroring frontend-3's light/dark values (zinc-900 page, darker sidebar, blue-400 primary with dark text in dark).
Core's welcome banner (`enable_welcome_banner`, set on the Speckle theme) shows on discovery pages only; it replaced the discourse-search-banner component, now disabled.

Phones are handled responsively rather than by Discourse's mobile/desktop view, because that view comes from the user agent and iPads or "Request Desktop Website" get desktop view on a phone-sized screen. `sp-responsive.scss` keys layout on width (≤767px) and touch sizing on `pointer: coarse` (44px post controls, 16px fields so iOS doesn't zoom); at narrow widths desktop view restacks the topic list the way mobile view does.

## Two looks: app and next

One codebase serves both Speckle app generations. The `look` setting picks which one the forum mirrors:

- **app**: app.speckle.systems (speckle-server-internal `packages/frontend-3`). The default.
- **next**: next.speckle.systems (speckle-next `packages/frontend-3`): cool-grey surfaces, Speckle blue with white text on fills in both modes, 10px card radius, 44px header.

Every look-specific value is a token override under `@if $look == next` in `common/color_definitions.scss` (colours) and `scss/sp-base.scss` (radius, header height). The rules themselves are shared, so a fix lands in both looks.

Readers choose in Preferences → Interface → Theme (`/my/preferences/interface`, signed-in only). The forum has two installs of this repo, both user-selectable:

| Install | `look` | `app_url` | Colour palette | Name readers see |
| --- | --- | --- | --- | --- |
| Speckle (#12), site default | app | https://app.speckle.systems | Speckle Light | Speckle (app.speckle.systems) |
| Speckle Next | next | https://next.speckle.systems | Speckle Next Light | Speckle (next.speckle.systems) |

The header button follows the look on purpose: a reader picks the Speckle they use, and the forum looks like it and opens it. Every other setting matches across the two. The dark palette is site-wide (Speckle Dark); the `--sp-*` tokens key on `look`, not on the palette, so next's dark mode still gets next's colours, and only core Discourse colours the theme leaves alone come from Speckle Dark. Keep the Speckle Next palettes not user-selectable, so a reader cannot pair one look with the other's palette.

## Update the live theme

1. Branch, raise `theme_version` in `about.json` (x.y.z: y for anything people notice, z for fixes), open a PR. The Version check fails until it's higher than `main`'s.
2. Merge the PR.
3. Admin → Customize → Themes → Speckle → **Check for updates** → **Update**. Repeat for **Speckle Next**: both installs track `main`, and one left behind drifts from the other.

Discourse checks for updates periodically but never applies them on its own, so step 3 is the deploy.
`mise run build` (or `./build.sh`) still produces `.dist/speckle-theme.zip` for an emergency manual upload.

## Live configuration (10 Nov 2026)

- Default theme: **Speckle (#12)**, installed from this repo. Components: Clickable Topic, search banner, speckle-banner, speckle-stylings.
- Colour schemes from `about.json`: Speckle Light (#7) on the theme; Speckle Dark (#8) via site setting `default_dark_mode_color_scheme_id`.
- Rollback options: **Speckle (zip build, rollback) (#11)**, the pre-git copy with schemes #5/#6; or **Air (#3)**, the original theme (dark scheme was core "Dark", #2).
- Modern Category + Group Boxes is not attached (fights the card styling).

## Branding images (10 Nov 2026)

`branding/` holds the cube images now set in site settings, replacing the old mascot face:

| Setting | New | Previous (rollback) |
| --- | --- | --- |
| `logo` | `branding/logo.png` (rendered from `branding/logo.svg`) | `/uploads/default/original/2X/e/ecadcd82c858b5eb7db6c57f09c0482ca9fa69ab.png` |
| `logo_dark` | `branding/logo_dark.png` (rendered from `branding/logo_dark.svg`) | `/uploads/default/original/2X/3/395a3578bc2ea9c08035a6f51fcb2adf62af8e73.png` |
| `logo_small` | `branding/logo_small.png` | `/uploads/default/original/2X/9/90e3846c51fda196732719e194c78ab6da41ad80.png` |
| `favicon` | `branding/favicon.png` (rendered from `branding/favicon.svg`) | `/uploads/default/original/2X/6/6c171f79cd9c3a081a985fbf56a151a1e83ab7cd.png` |
| `apple_touch_icon` | `branding/apple_touch_icon.png` (rendered from `branding/favicon.svg`) | `/uploads/default/original/2X/6/6c171f79cd9c3a081a985fbf56a151a1e83ab7cd.png` |

The favicon and touch icon are the cube with an amber speech-bubble badge, so forum tabs stand apart from the app (plain cube) and the docs (green page badge). To re-render after editing the SVG:

```sh
rsvg-convert -w 48 -h 48 branding/favicon.svg -o branding/favicon.png
rsvg-convert -w 108 -h 108 branding/favicon.svg | convert - -background white -gravity center -extent 180x180 -flatten -alpha off branding/apple_touch_icon.png
```

The logo is the same lockup as the docs (`speckle-docs-NEW/logo/`): cube, "Speckle" in the docs outline, then the section name in Inter Medium at the docs' size, `#7C7C7D` on light and `#C4C4C4` on dark. The header logos carry no badge; the word names the site. To re-render:

```sh
rsvg-convert -h 80 branding/logo.svg -o branding/logo.png
rsvg-convert -h 80 branding/logo_dark.svg -o branding/logo_dark.png
```

The theme also keeps the full logo in the desktop header when scrolled (`home-logo-minimized` transformer), so `logo_small` mostly matters on mobile.

## After a Discourse upgrade

Open `/auth/speckle` signed out and check the sign-in interstitial still shows the Speckle card and, below it, "Other ways to log in". That link lives in `common/footer.html`, hidden unless the page's `.omniauth-confirm` markup is present, so a core markup change hides it silently.
