# whaledrop.app

Landing page and privacy policy for [Whale Drop](https://whaledrop.app), an Android app that
helps you drink more water. Static pages served by GitHub Pages on the `whaledrop.app` domain
(see the `CNAME` file).

- `index.html`: the landing page in five languages (full-screen video, numbers band, screens,
  gallery, privacy). The Italian text lives in the HTML; the other languages are in the `I18N`
  dictionary at the bottom of the page, applied through `data-i18n` by the generator. It is the
  `x-default` page and only routes: a script in its head sends visitors straight to `/xx/` for
  their browser's language (old `?lang=xx` links included), so it does not compete with `/en/`
  as a duplicate on Google. Without JavaScript the Italian page below stays visible. Being a
  redirect, it is the one page left out of the sitemap.
- `privacy/index.html`: the privacy policy in Italian, English, German, French and Spanish, one
  `<section data-lang>` per language with its `data-title` and `data-description`. It is the
  `x-default` page (`?lang=xx` redirects to `/xx/privacy/`) and the URL given to the Play
  Console: `https://whaledrop.app/privacy/`.
- `delete-data/index.html`: how to delete your data, same shape as the privacy page. It says
  that nothing is kept on servers and gives the steps to delete everything from the phone. It
  is the URL given to the Play Console for the data deletion question:
  `https://whaledrop.app/delete-data/`. The steps must match what the app really offers: when
  the app gets its own "delete data" setting, add it as the first step in all five languages.
- `tools/build_i18n.py`: generates the static per-language pages `/it/`, `/en/`, `/de/`, `/fr/`,
  `/es/`, `/<lang>/privacy/` and `/<lang>/delete-data/` from the pages above (text, `lang`, title, description and
  canonical already in the HTML, `hreflang` links for Google), plus `sitemap.xml`. The Pages
  workflow runs it before uploading, so the outputs are in `.gitignore` and never committed;
  run `python tools/build_i18n.py` locally to preview them. It stops with an error if a source
  page no longer has the shape it expects (for example a `data-i18n` key missing in a language).
  It also sets the downloads counter (`band.4n`) from the public Play listing: it reads the
  English bucket ("10K+") and writes it in each language the way the Play listing does
  ("10K+", "10K+", "10.000+", "10 k+", "10 mil+"). If Play cannot be
  reached or changes its markup, the values written in the `I18N` dictionary are used instead.
  The workflow also runs once a day, so the counter moves up on its own when the bucket does.
- `img/`: `promo.mp4` (muted, 960 px, looping) with `promo-poster.jpg`, the two gym photos, the
  localized Google Play badges as SVG, the flags, and `logo.svg` derived from the app icon's
  vector drawable.
- `img/qr-play.svg`: QR code for the Play Store listing, shown in the hero only on wide screens
  with a mouse (scanning your own phone screen makes no sense). Regenerate it only if the store
  URL changes: `pip install segno`, then
  `segno.make(url, error='m').save('img/qr-play.svg', scale=10, border=2, dark='#0F2238', light='#FFFFFF')`.
- `img/shots/<lang>/1..10.webp`: the gallery, 540 x 1080. 1-8 are the eight phone store screenshots
  (`app/src/main/play/listings/<lang>/graphics/phone-screenshots/` in the app repository), 9-10 the
  watch (tile and app) drawn in a round watch frame with the same background and caption style,
  shown before the Pro image (8).
- `.nojekyll`: tells Pages to serve the files as they are, without Jekyll.

Publishing is a push to `main`: Pages rebuilds on its own within a minute.
