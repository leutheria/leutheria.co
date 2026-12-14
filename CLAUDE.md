# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

The corporate website of **Leutheria** (SARL, RCS Paris, SIREN 891978819) — a French
e-commerce company selling everyday essentials to businesses and households across Europe.
The copy speaks in themes (retail & point of sale, kitchen & catering, office & business):
never name individual products or the marketplaces they sell on. Manufacturers are pointed
to `company.sourcingEmail`. Next.js 16 App Router, TypeScript,
Tailwind v4, bilingual EN/FR via next-intl, deployed on Vercel. It replaced a WordPress
(Roots Bedrock) install.

Read `README.md` first. The points below are the ones that are easy to get wrong.

## Twin site

**arnova.fr** (`/Users/guillaume/Sites/arnova/arnova.fr`, GitHub `arnova-sas`) is built from the same template: same components, layout, header,
footer, contact form, token names in `globals.css` and checks in `scripts/`. Mirror every layout or
component change there, so the two sites keep presenting the template the same way (language switch
`FR | EN`, same form labels, same class names). Only brand content differs: names, colours, copy,
logo, links (Leutheria's Facebook link, Umami analytics) and the URL structure, which each site
inherited and must keep.

## Conventions

- **Package manager is pnpm.** Never npm or yarn. Its version is pinned by `packageManager` in
  `package.json`, and `pnpm-workspace.yaml` lists the dependencies allowed to run install scripts
  (`allowBuilds`; pnpm fails the install on a new unlisted one).
- **Formatting is Biome**, not ESLint: 4-space indent, 120 columns, single quotes,
  no semicolons, trailing commas `es5`. Run `pnpm lint:fix` after editing.
  Prettier handles CSS / Markdown / YAML only.

## URL structure is inherited — treat it as fixed

English is the default locale and unprefixed; French is `/fr`. The per-locale pathname
spellings (`/contact-us`, `/fr/contactez-nous`, `/legal-mentions`, `/fr/mentions-legales`)
were inherited from the WordPress site so that indexed URLs survived the migration.
Changing them silently costs SEO. The retired URLs (`/about`, `/fr/a-propos`,
`/fr/bonjour`) are permanently redirected in `next.config.ts` — keep those redirects.

## i18n rules

- Every user-facing string lives in `messages/en.json` + `messages/fr.json`. Never
  hard-code copy in a component.
- Import navigation from `@/i18n/navigation`, never from `next/link` / `next/navigation`.
- Messages are ICU MessageFormat: use `’`, not `'` — a straight apostrophe silently
  escapes the rest of the message. Pass literal numbers (years) as strings, or ICU
  applies digit grouping.
- Adding a key means adding it to **both** catalogues; `scripts/check-messages.mjs`
  fails CI otherwise, and TypeScript types keys off `en.json` only.
- Adding a route means adding it to `pathnames` in `src/i18n/routing.ts`, creating the
  folder under `src/app/[locale]/` named after the **internal** path (the English
  spelling), and giving it `generateMetadata` with `buildAlternates(...)`.

## Company / legal data

`src/config/company.ts` is the single source of truth. Legal values come from the public
French registry — do not edit them from memory; re-check against
`https://recherche-entreprises.api.gouv.fr/search?q=891978819`. Prose about those facts
belongs in the message catalogues, not the config.

## Brand and colour

`src/app/globals.css` is the only place colours are defined. Never hard-code a hex in a
component. The palette derives from the logo: `--accent` is `#327571`, the mark's deepest
green. Every foreground/background pair must stay at WCAG AA — `pnpm check:contrast`
enforces it.

`themeColor` in `src/lib/metadata.ts` (the `theme-color` meta and the web manifest) repeats
`--background` for both schemes: update it with that token.

The logo is inlined in `src/components/logo.tsx` from the brand's Illustrator export
`logo-square.svg` (kept outside the repo: there is no `Brand/` folder here), with the
Illustrator `<style>` classes resolved to literal `fill` attributes (global class names
inside an inline SVG collide). It needs no dark variant. If the logo is revised, re-inline
it there and regenerate `src/app/icon.svg`, `src/app/apple-icon.png` and `public/og-image.png`.

## Contact form

Posts directly to Web3Forms from the browser — no API route, no server-side secret.
`NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY` is public by design. Validation rules live in
`src/lib/contact-form.ts` and return error _codes_ resolved against `Contact.errors.*`;
keep them locale-agnostic.

## Analytics

Umami, self-hosted by SILARHI, loads on every page from `company.analytics.scriptUrl`
(`analytics.leutheria.co`, proxied by Cloudflare) in `src/app/[locale]/layout.tsx`. See
`README.md` § Analytics.

- Keep `data-domains="leutheria.co"` on the script tag: it keeps `pnpm dev` and Vercel
  previews out of the stats.
- The privacy and cookies pages describe exactly what the tracker does (no cookie, a read of
  `localStorage['umami.disabled']`, Cloudflare and SILARHI as recipients). A change to the
  tracker, its host or its attributes means updating both pages and their `*_UPDATED_ON`.
- Track events with tool-agnostic `data-analytics-event` / `data-analytics-*` attributes read
  by our own listener, which alone calls `window.umami`. Never `data-umami-event*`.
