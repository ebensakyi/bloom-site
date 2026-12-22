# Bloom marketing site

The page behind the App Store **Marketing URL** field. One static HTML file plus
four images — no build step, no dependencies.

```
index.html          the page
img/02_home.png     real app screenshots, downscaled from
img/03_calendar.png store_assets/ios/screenshots/6.9/
img/04_insights.png
img/08_privacy.png
img/icon.png        app icon, used as the favicon and the og:image
```

## Publishing it

It is a static site, so anything that serves files works. The simplest route,
matching where the privacy policy already lives:

1. Create a public GitHub repo named `bloom-site`.
2. Commit the contents of this folder at the repo root.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/`.

That gives you:

```
Marketing URL   https://ebensakyi.github.io/bloom-site/
```

Paste that into App Store Connect under App Information. The field is optional,
but Support URL is not — that page still needs writing.

## What is and isn't claimed

Every statement on the page is taken from `store_assets/listing/full_description.txt`
or the published privacy policy. There are no user counts, ratings, testimonials,
award badges or accuracy claims, because none of those would be true. The
screenshots are real captures of the app, not mockups.

The medical disclaimer at the bottom is the same wording as the store listing and
should stay.

## Before you publish

- **Add the store badges.** `index.html` has a comment in the hero marking where
  they go. There are no download links yet because the app is not live.
- **Check the links out.** The masthead and footer both point at
  `https://ebensakyi.github.io/bloom-privacy/` and `ebensakyi@gmail.com`.

## Design

Shares the tokens, type scale and dark-mode handling of the privacy policy page
so the two read as one site: Plus Jakarta Sans, the rose palette from
`lib/app/theme/bloom_colors.dart`, 18px card radius, hairline rules.

## Editing

Open `index.html` and edit it. To preview:

```bash
cd marketing_site && python3 -m http.server 8000
```
