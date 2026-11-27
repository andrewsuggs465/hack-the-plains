# Hack the Plains

Event site. Astro, static, no client JavaScript.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output in dist/
npm run check    # lists unwritten copy, TBDs, and empty links
```

## Editing content

All text lives in `src/data/`:

| File | Page |
| --- | --- |
| `event.yaml` | Dates, venue, registration, hosts, contact |
| `schedule.yaml` | Schedule |
| `faq.yaml` | FAQ |
| `sponsors.yaml` | Sponsor logos on the home page (hidden while empty) |
| `sponsorship.yaml` | `/sponsor` |
| `guide.yaml` | `/guide` (times repeat `schedule.yaml`) |

Text starting with `COPY:` shows on the site with a dashed outline until replaced.

To open registration, set `registration.status: open` and `registration.url` in `event.yaml`.

## Theme

Follows the AU Mesh x IEEE Hackathon brand guidelines: The Grid on blue as
the ground, white blocks for text, Acumin Pro and Auger Mono. Colors and
faces are in `src/styles/theme.css`. Keep the contrast notes in that file true.

The brand fonts are Adobe Fonts. Libre Franklin and DM Mono stand in until a
kit is added (see the comment in `Layout.astro`).

## Images

All from the designer. Put them in `public/` and reference them by path.

| Asset | Where | Size |
| --- | --- | --- |
| Event logo | `public/logo.svg` (full lockup) and `public/logo-mark.svg` (same file with the host marks removed), set in `event.yaml` | SVG |
| Schematic symbols | `public/symbols/`, from `hack-the-plains-symbols`, recolored white; placed in `src/components/Symbols.astro` | SVG |
| Favicon | `public/favicon.svg`, uncomment in `Layout.astro` | SVG |
| Social image | `public/og.png`, uncomment in `Layout.astro` | 1200x630 |
| Host and partner logos | `public/logos/`, set `logo` in `event.yaml` | SVG, 40px tall on screen |
| Sponsor logos | `public/logos/sponsors/` | SVG, 56px tall on screen |

## Deploy

Pushing to `main` deploys to GitHub Pages at https://hacktheplains.org.

Link to files in `public/` through `url()` from `src/lib/url.ts`.
