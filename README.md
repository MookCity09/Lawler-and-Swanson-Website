# Lawler-and-Swanson-Website

## Page addresses

Links use short addresses (`about`, not `about.html`; the home page is `/`). GitHub Pages serves `about.html` at
`/about` automatically, so the files keep their names. On another host, turn on extensionless URLs first.
Opening the files directly from a computer won't follow links between pages; use a local web server that
supports extensionless URLs.

## Photos

The pages use web-sized copies, cropped from the full-size originals (`AmyFAV.jpg`, `Outside1.jpg` and so on)
in the same folder. The originals are not loaded by any page and don't need to be uploaded to a web host.

| File in `images/` | Original | Where it appears |
| --- | --- | --- |
| `amy-swanson-desk.jpg` | `Amy5` | Home, Meet Your Attorney |
| `office-corner.jpg` | `Outside4` | Home, About the Firm |
| `team-group.jpg` | `Group` | Home, The staff |
| `office-amy-sign.jpg` | `OutsideAmy` | About, Who We Are |
| `office-front-wide.jpg` (and `-1000`) | `Outside1` | About, above the closing call panel |
| `staff-*.jpg` | `AmyFAV`, `JodiFAV1`, `DebFAV`, `JoshFAV` | Attorney & Staff |
| `office-sign-closeup.jpg` | `Outside6` | Attorney & Staff, In Memoriam |
| `office-street-view.jpg` | `Outside3` | Contact, beside the map |
| `social-share.jpg` | `Outside6` | Preview image when a page is shared |

To replace a headshot, crop it to 4:5, resize to 1000 x 1250 px (about 100 to 200 KB) and save it over the
same file name.

## Motion

Motion is drawn and quiet: furrow lines, the survey grid and rules draw themselves, headings rise
line by line, photos uncover and settle. All of it respects the visitor's "reduce motion" setting.
Shared timing curves live at the top of `css/style.css` (`--ease`, `--ease-ink`).

Each page's `<head>` adds a `js` class (so revealed content never flashes) and removes it again after
4 seconds if `js/main.js` hasn't finished, so the page can never stay hidden.

After changing `css/style.css` or `js/main.js`, bump the `?v=` number on their links in every page so
returning visitors get the new files.
