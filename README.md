# specenvoy-art

Self-hosted artwork for [specenvoy.com](https://www.specenvoy.com) — currently the
**Bible in art** set served across the site's Faith corner
([/faith/art/](https://www.specenvoy.com/faith/art/)).

Sibling of `specenvoy-models` and `specenvoy-rag`, same storage pattern:

- **Images live on GitHub release assets, not in git.** One release per set+version
  (tag `bible-v1`); assets are flat files named `<work-id>-<rendition>.webp`.
- The site serves them **same-origin** through a Cloudflare Pages function
  (`/artwork/<set>-<version>/<file>` → this repo's release download), edge-cached
  hard — URLs are immutable, so a content change means a new `-v2` release plus a
  pointer bump in the site's `faith/art/data.js`.
- The site keeps Wikimedia Commons as an automatic **fallback** if an asset is
  missing, and links every work's Commons source page for the full-resolution
  original.

## Renditions

| suffix | size | used for |
| --- | --- | --- |
| `-t.webp` | 640 px long edge, q80 | passage bands, gallery cards |
| `-m.webp` | 1600 px long edge, q78 | lightbox display |

Originals are **not** rehosted (some Commons scans run to hundreds of MB); the
lightbox links to the source page instead.

## Provenance & licensing

Every work is **public domain**, **PDM**, **CC0**, or **CC BY(-SA)** — verified at
build time against the Wikimedia Commons imageinfo API. Machine-readable provenance
for every work (title EN/中文, artist, year, holding collection, source file + page,
original pixel size, license, renditions) lives in [`manifest.json`](manifest.json);
[`CREDITS.md`](CREDITS.md) is the human-readable version. Faithful reproductions of
public-domain 2-D works do not acquire a new copyright (Bridgeman v. Corel); CC-BY
items keep uploader attribution via their source links, and reduced copies carry the
same license.

## Regenerating

Everything is built from the site repo (`specenvoy-site`):

```
node tools/faithart/build.mjs          # curation → data.js + manifest.json
SHARP_DIR=… node tools/faithart/fetch-images.mjs   # download + encode into this repo
gh release create bible-v1 images/*.webp manifest.json -R hungryalgo/specenvoy-art
```

Curation source of truth: `specenvoy-site/tools/faithart/scenes.mjs`.
