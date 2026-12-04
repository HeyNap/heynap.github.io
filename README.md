# heynap.app

The HeyNap website, served by GitHub Pages from this repo (`main`, root) at
https://heynap.app. Plain HTML and one stylesheet; no build step. GitHub Pages
runs Jekyll over it, which copies the pages as they are (`_config.yml` only adds
`.well-known` and leaves out `tools/` and the docs).

Setting up the domain, GitHub, the stores and the search consoles: [SETUP.md](SETUP.md).

## What's here

| Path | What |
|---|---|
| `index.html` | The home page (en-US): value, three store screenshots, questions, store badges |
| `support/` | Contact, subscriptions, restoring purchases, deleting data (`/support/#delete`) |
| `privacy/`, `terms/` | The legal pages, for the app as it is: offline, no accounts, Firebase and Amplitude for usage data and crash reports. Accounts or sync need them updated first (the 26 Oct accounts-ready versions are in git: `a643f52`) |
| `404.html` | Not found |
| `assets/site.css` | All styles (the app's palette: Dusk since the 1.0.4 release, Slate before) |
| `assets/lang.js` | Closes the footer's language picker on a click elsewhere |
| `ro/`, `en-GB/`, … | The home page per App Store locale (see below) |
| `assets/fonts/` | Quicksand and Lato, subset to Latin + Latin Extended (Romanian and most European languages), WOFF2, self-hosted (no Google Fonts requests) |
| `assets/img/` | Icons, store screenshots per locale (`store/`), App Store and Google Play badges per language, social cards |
| `robots.txt`, `sitemap.xml`, `llms.txt` | For search engines and AI assistants |
| `site.webmanifest` | Icons, and `related_applications` for Android's install prompt |
| `.well-known/` | `apple-app-site-association` (universal links, password autofill), `assetlinks.json` (Android app links), `security.txt` |
| `CNAME` | The custom domain |
| `tools/` | Not published: the icon and social card sources and the asset build |

## Placeholders to fill

- `REPLACE_WITH_PLAY_APP_SIGNING_SHA256` in `.well-known/assetlinks.json`.

## Rebuilding the images

```bash
tools/build-assets.sh
```

It renders the icon from the Icon Composer layers (`tools/icon-layers/`, copied from
`../appicon/icon-composer.icon`) in Chrome for Testing, the social cards from
`tools/og.html` (which uses `tools/screens/next-nap.png`; the screens there are 780 × 1768,
captured from the app's harness with `heynap/review/capture.py`, in the palette the
app ships (Dusk since 1.0.4; `palette=dusk`): `app tab=today now=2026-09-19T10:15`, `log log=addmore`,
`app tab=stats now=2026-09-19T20:30`). Needs `node`, `cwebp`, `pngquant`, `oxipng`.

## The home page per locale

One home page per App Store locale (`storeLocales` in the app's
`lib/harness/store_shots.dart`): en-US at the root, every other locale in a folder named
by its id (`/ro/`, `/en-GB/`, `/zh-Hant/`, …). They are all written by

```bash
python3 tools/build-locales.py
```

from `tools/site-i18n/<locale>.json` (the page's words; edit those, never the pages) and
`tools/site-i18n/_store.json` (each screenshot's alt text: its `storeCopy` headline and
sub-line, never read off the image). It also writes the footer's language picker into
every page, the hreflang links, the home pages' entries in `sitemap.xml`, and every
store link on the site, `llms.txt`'s and `site.webmanifest`'s included (see "Store links").

- **The screenshots:** the first three of `../heynap/fastlane/ios/screenshots/<locale>/`
  (`1_iphone_ring`, `2_iphone_remind`, `3_iphone_add`) as WebP in
  `assets/img/store/<locale>/`: `<n>.webp` 300 wide (`cwebp -q 72`) and `<n>@2x.webp`
  600 wide (`cwebp -q 70`), resized with `sips -Z 650` / `-Z 1300`. Redo them after
  `review/store_export.py` changes the PNGs.
- **`_store.json`:** after `storeCopy` changes, re-export it with a throwaway Dart file in
  the app's `tool/` that prints `storeLine(locale, id)` for `ring`, `remind` and `add`
  of every `storeLocales` entry.
- **The badges:** `assets/img/badge-app-store-<locale>.svg` from Apple's badge tool
  (`https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/<lang-region>?size=250x83`,
  e.g. `ro-ro`, `nb-no`, `zh-tw`); English locales share `badge-app-store.svg`, fr-CA
  uses fr-FR's. Their alt text, Apple's wording, is `BADGE_ALT` in the script.
  Google's: `assets/img/badge-google-play-<locale>.png` from
  `https://play.google.com/intl/en_us/badges/static/images/badges/<lang>_badge_web_generic.png`
  (e.g. `es-419`, `fr-ca`, `pt-br`, `pt` for pt-PT, `zh-tw`), cropped to the badge's
  edges and shrunk with `pngquant --quality 70-95` and `oxipng -o 4` (about 5 KB); English
  locales share `badge-google-play.png`. Their alt text, the badge's wording, is
  `play_alt` in each locale's JSON. The Play link's `hl` is `LOCALES`' last column.
- **A new locale:** its entry in `LOCALES` (the script), its JSON, its screenshots and
  badge, then run the script.

## Store links

Every App Store and Google Play link on the site says where it sat, so installs from the
site can be told apart from ads, search and other sites (4 Dec; browsers' web referrers
alone are unreliable). `tools/build-locales.py` writes them all: the home pages' badges
and Smart App Banner, and the links in `llms.txt` and `site.webmanifest`. Never edit a
store link by hand; change the script and run it.

| Where | source | placement | campaign | Apple's `ct` |
|---|---|---|---|---|
| Home page, the badges under the headline | `website` | `hero_badge` | the locale | `web-hero_badge-ro` |
| Home page, the badges at the end (after the questions) | `website` | `bottom_badge` | the locale | `web-bottom_badge-ro` |
| Safari's Smart App Banner (iPhone, iPad; App Store only) | `website` | `smart_banner` | the locale | `web-smart_banner-ro` |
| `site.webmanifest` (Chrome's install prompt on Android) | `website` | `install_prompt` | `all` | `web-install_prompt-all` |
| `llms.txt` (AI assistants) | `llms_txt` | `download_list` | `en_us` | `llms_txt-download_list-en_us` |

The locale is its id in lower case with `_` for `-`: `en_us`, `ro`, `pt_br`, `zh_hant`.
Every value is one lower-case word (letters, digits, `_`): the app keeps Play's as they
come. The support page's links to the stores' subscription pages aren't install links
and carry nothing.

- **Google Play:** Play's install referrer, `referrer=` after `hl=`, URL-encoded:
  `…?id=app.heynap.mobile&hl=ro&referrer=utm_source%3Dwebsite%26utm_medium%3Dhero_badge%26utm_campaign%3Dro`
  (`&amp;` in HTML). Play hands it to the app at its first launch (it keeps it 90 days).
  From app 1.0.5 on, with Share usage data on, it lands on the parent's Amplitude user:
  `install_source` (`website`, `llms_txt`), `utm_source`, `utm_medium` (the placement),
  `utm_campaign` (the locale), and the event `install_attributed`. An install from Play
  without a link of ours reads `organic`; a link with no referrer, `not_set`. Chrome's
  install prompt passes the manifest's referrer on, with its own `playinline=chrome_inline`
  after it, which the app ignores.
- **App Store:** an App Store Connect campaign: `pt` (the provider token, one for the
  developer account, `APPLE_PROVIDER_TOKEN` in the script), `ct` (the campaign token,
  `<source>-<placement>-<campaign>` with `website` shortened to `web`; Apple takes up
  to 30 characters, the script refuses more) and `mt=8`, after Russian's `l=ru`:
  `…/ro/app/id6827578736?pt=…&ct=web-hero_badge-ro&mt=8`. The Smart App Banner carries
  them as `affiliate-data=pt=…&ct=…&mt=8` (Apple's help says a banner can carry both
  tokens but gives no syntax; this is the form developers use, so check that
  `web-smart_banner-*` campaigns show up). With
  `APPLE_PROVIDER_TOKEN` empty the App Store links carry no campaign. Apple keeps `ct`
  to itself: the app can't read it, and it isn't on Amplitude. It shows only in App
  Store Connect › Apps › HeyNap › Analytics (Acquisition › Campaigns, or Metrics with a
  Campaign filter), as totals: a first-time download counts when it comes within 24
  hours of the tap, the latest campaign link tapped gets the credit, a campaign appears
  once five people have downloaded through it, and any figure under 5 is hidden.
  Downloads and sales count everyone; usage figures (sessions, retention) only people
  who share analytics with developers.
- **Tagging a new link:** build it in the script with `app_store(source, placement,
  campaign, cc, l)` and `google_play(source, placement, campaign, hl)`, a new
  placement a new word (`web-<placement>-zh_hant` leaves it 18 characters), and add its
  row above. A link elsewhere (an ad, a post) uses the same parameters with its own
  source (the app's CLAUDE.md, "Ad links to Play").

The support, privacy and terms pages stay English for now.

With more than a handful of pages, move the shared header, footer and head into
Jekyll includes; GitHub Pages already builds with Jekyll.
