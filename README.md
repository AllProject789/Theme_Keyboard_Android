# Theme_Keyboard_Android — content repo

Themes, wallpapers and art for the Kawaii Keyboard Android app. **Content only — no code.**

The app reads this repo directly over a CDN with no token. Publishing a commit here is what
makes a change live in every installed app, on its next cold start.

## Layout

```
catalog/v1/
  index.json        ← the only file the app polls; carries revision + a sha256 per file
  themes.json
  wallpapers.json   ← structured, empty until content lands
  art.json
  categories.json
assets/
  themes/<id>/      preview, background, keycap_normal/special/space/special_row3,
                    popup, effect, font.ttf, sound.mp3   (a missing piece is simply absent)
  wallpapers/<id>/  preview, full
```

`v1` is the schema version. A breaking change becomes `v2`; `v1` keeps being served so apps
already in the wild never break.

## Read URLs

```
https://cdn.jsdelivr.net/gh/AllProject789/Theme_Keyboard_Android@main/<path>
https://raw.githubusercontent.com/AllProject789/Theme_Keyboard_Android/main/<path>
```

jsDelivr is the first choice and caches hard, so a publish can take minutes to reach everyone.
`index.json` is read from `raw` first, so the revision poll is never stale.

## How to change it

Through the dashboard, not by hand — it validates, bumps `revision`, recomputes every `sha256`
and writes all five files in one commit, so readers never see a half-written catalog.

Editing a file here directly without bumping `revision` in `index.json` means no app will
notice the change.

## Rules

- **`id` is permanent.** It is what an install has already unlocked and stored. Rename the
  `name`, never the `id`. To retire a theme set `available: false` rather than deleting it.
- **A missing asset stays missing.** No substitutes — the app renders a theme without its
  optional pieces.
- This repo is read-only to the app. Nothing here holds a token or a secret.

Schema and full detail: the app project's `docs/remote_catalog.md`.
