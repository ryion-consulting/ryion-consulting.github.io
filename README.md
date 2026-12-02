# RyionSite

The public website for every Ryion app: product pages, how-to guides, and the
privacy policies and support pages App Store Connect requires. It is served
as one static site (GitHub Pages), with one folder per app.

```
build.py                   Writes every page below from site/ (python3 build.py)
site/content.py            Copy for the home page and the three product pages
site/pages/<App>/*.html    Copy for the guides, FAQ, support and privacy pages
almanac.css, almanac.js    The one stylesheet and script every page uses
index.html                 Ryion home                                   (generated)
.nojekyll                  Serve files as they are (no Jekyll), for every folder
BillCompass/               Bill Compass (iPhone, iPad, Mac)
WhereaboutsCompass/        Whereabouts Compass (iPhone, iPad)
CinematicTeleprompter/     Cinematic Teleprompter (iPhone, iPad)
```

Every `.html` page is generated: edit `site/`, then run `python3 build.py`
and commit both. The design is "Almanac": paper and ink, one serif
(Fraunces), hairline rules, and each app in its own colour. Each app folder
holds its pages, `assets/icon.png` and the screenshots the pages show, in
`assets/screens/`. Links are relative, so the site works at any
address, whether that is `<org>.github.io/RyionSite/`, a `<org>.github.io`
repository, or a custom domain.

The page addresses are fixed: the apps link to their privacy pages
(Cinematic Teleprompter's paywall opens `CinematicTeleprompter/privacy.html`),
and App Store Connect holds the support and privacy URLs.

## Pages per app

| App | Product page | Privacy policy | Also |
| --- | --- | --- | --- |
| Bill Compass | `BillCompass/index.html` | `BillCompass/privacy.html` | features, guide, sync, FAQ, support |
| Whereabouts Compass | `WhereaboutsCompass/index.html` (includes How to Use and FAQ) | `WhereaboutsCompass/privacy.html` | `support.html` |
| Cinematic Teleprompter | `CinematicTeleprompter/index.html` (includes How to Use, Pricing and FAQ) | `CinematicTeleprompter/privacy.html` | `support.html` |

The product pages' copy is in `site/content.py`; every other page's is its
fragment in `site/pages/<App>/`, plain HTML with a title and description
comment at the top.

## App Store media

This repository only hosts the website. The App Store screenshots and App
Preview videos live with each app, in the app's own repository.

## Writing the copy

Every claim on these pages was checked against the app's source rather than
assumed. Menu items, buttons and settings are named exactly as the app shows
them, so a reader can find what a page points to. When an app changes what
it stores, sends or asks permission for, update its privacy page and the date
at the top of it.

## Adding an app

1. Make a folder named after the app, e.g. `NewApp/`, with `assets/icon.png`
   (256 px) and its screenshots in `assets/screens/`.
2. Add it to `APPS` in `site/content.py`, and give it a colour: a `hue-…`
   class in `almanac.css` (light and dark).
3. Add `site/pages/NewApp/privacy.html` and `support.html` (App Store Connect
   asks for a support URL), and list them in `DOC_PAGES` in `build.py`.
4. Run `python3 build.py`.

## Previewing

```
python3 -m http.server
```

Then open <http://localhost:8000/>.
