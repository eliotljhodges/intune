# Images

All photos are in place — nothing to download.

## What the site uses

| File | Size | Where it appears |
|---|---|---|
| `home-hero.jpg` | 1200×1600 | Home page, centred group portrait |
| `about.jpg` | 1800×1350 | About page, top |
| `organizations.jpg` | 1400×1050 | Organizations page, top |
| `aidan-hodges.jpg` | 800×1000 | Members page |
| `eliot-hodges.jpg` | 800×1000 | Members page |
| `eloise-hodges.jpg` | 800×1000 | Members page |
| `natalie-hodges.jpg` | 800×1000 | Members page |

The four member portraits are cropped to a 4:5 ratio so the rows line up.

## Icons

| File | Purpose |
|---|---|
| `favicon.svg` | Bass clef. Used by modern browsers at any size. |
| `../favicon.ico` | Fallback for older browsers. Contains 16, 32, and 48px versions. |
| `apple-touch-icon.png` | 180×180, used when someone saves the site to an iOS home screen. |
| `favicon.png` | 64×64 PNG copy, kept for anything that wants a plain PNG. |

All sizes use the same artwork. To change the icon, edit `favicon.svg` and
re-export the other sizes from it.

## `originals/`

Your untouched uploads, kept for reference. Nothing links to them, so they're
safe to delete — though they cost about 2 MB in the repo if you keep them.

## Replacing a photo

Drop in a file with the same name and roughly the same proportions. If the
dimensions change, update the `width` and `height` attributes on the matching
`<img>` tag so the browser reserves the right space while loading.

Keep files under about 400 KB. [Squoosh](https://squoosh.app) is a free
in-browser compressor.
