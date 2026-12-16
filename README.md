# Theme_Keyboard_Android — content repo

Themes, wallpapers and art for the Kawaii Keyboard app. Every install reads this repo on its next
cold start, so a change published here goes live without a Play Store release.

**Do not hand-edit the JSON.** It is generated, and `index.json` carries a sha256 of every file —
an edit that misses the hash is ignored by the app. Publish through the dashboard
(`dashboard/` in the app repo) or regenerate with `tools/build_catalog.py`.

## What lives where

Two homes, because one does not work for both jobs.

| | Here, in git | In a GitHub Release |
|---|---|---|
| | `catalog/v1/*.json`, `assets/**/preview.webp` | `<theme_id>.zip`, one per theme |
| Size | ~8 MB | ~103 MB |
| Served by | jsDelivr, raw as fallback | `objects.githubusercontent.com` |
| Fetched | on every cold start | once, when a theme is applied |

**jsDelivr refuses any package over 50 MB.** The first cut of this repo held every asset — 164 MB —
and jsDelivr answered `403 Package size exceeded the configured limit of 50 MB` for every file.
Keeping only the JSON and 720 px previews in git holds it near 8 MB, so the CDN serves it again.

`index.json`'s `release_tag` names the release the app pulls bundles from. Publishing new assets
means a new tag and a bumped `revision`.

## Layout

```
catalog/v1/index.json        revision, release_tag, sha256 of every file below
           themes.json       175 themes, 164 available
           wallpapers.json   empty, structured, ready for content
           art.json          sticker / kaomoji / text-art packs
           categories.json   display order and labels
assets/themes/<id>/preview.webp    720 px card preview
```

Each release zip holds `background.webp`, `keycap_normal.webp`, `keycap_special.webp`,
`keycap_space.webp` and, when the theme has them, `keycap_special_row3.webp`, `popup.webp`,
`effect.webp`, `font.ttf`, `sound.mp3`. A missing piece is simply absent — never substituted.

The full schema is `docs/remote_catalog.md` in the app repo.
