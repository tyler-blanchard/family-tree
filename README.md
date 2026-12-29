# Blanchard–Snyder Family Tree

An interactive, sourced family tree for the Blanchard and Snyder families — six generations from Prince Edward Island, London and Ontario to today.

**Live site:** https://tyler-blanchard.github.io/family-tree/

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The whole website: layout, styles, logic and the family data (in the `<script id="ft-data" type="application/json">` block). No build step, no dependencies besides Google Fonts. |
| `photos/` | Photos used on the site: the shared Blanchard stone at St. Anthony's, the 1835 *Despatch* newspaper notice, the 1939 obituary, the McDougall / Ivy May / Zena markers in Hamilton, and the original tree screenshot. |
| `README.md` | This file. |

## What the site does

- **Family tree** — a pannable, zoomable chart of 31 people with cameo portraits. Click anyone for dates, places, parents, marriages, children, confidence and sources. Drag to move; pinch or Ctrl/⌘-scroll to zoom.
- **Family lines** — a summary of each line: Blanchard; the Acadian in-laws (Doucet, Gallant, DesRoches); Snyder & Fennell; McDougall & Mornington; and the Goulet step-family.
- **Stories** — six short histories: the sinking of the *Despatch* in 1835, the stone at St. Anthony's, Jeremie's two marriages, Martha and Charlotte at Mill Road, Plumstead to Hamilton, and the Ontario Snyders and Fennells.
- **People** — the full list of 76 people with search and filters.
- **Sources & method** — how everything was checked, the confidence scale, corrections to the original tree, open questions, and every source.

## Confidence labels

| Label | Meaning |
| --- | --- |
| **Confirmed** | Supported by a record or primary source (headstone photo, death registration, GRO index entry, obituary). |
| **Secondary sources** | Two or more independent compilations agree (Find a Grave, WikiTree, published genealogies). |
| **Uncertain** | Sources conflict, or the link is an inference (marked in the person's notes). |
| **Not found** | No public record located. |

## Privacy

Living family members are shown only with what appears in the family tree or in published obituaries (name, birth year, "Living"). No living person was researched online. The page carries a `noindex` tag so search engines skip it.

## Editing the data

Everything is in `index.html`. Search for `<script id="ft-data" type="application/json">` — it is a single JSON object:

- `people` — one record per person (`born`, `died`, `bornPlace`, `diedPlace`, `burial`, `father`, `mother`, `spouses`, `children`, `bio`, `flags`, `sources`, `photos`, `conf`).
- `sources` — every source URL keyed by id.
- `photos` — photo files and captions.
- `lines`, `stories`, `corrections`, `gaps`.
- `tree` — card positions and family connections for the chart.

To add a portrait photo: save it as `photos/portraits/<person-id>.jpg` (e.g. `photos/portraits/firmin.jpg`), then add it to the `meta.portraits` map in the data — `"firmin": "photos/portraits/firmin.jpg"` — and the site shows it in place of the illustrated cameo. Person ids are listed in `people`.

## A note on accuracy

Facts were checked on 29 December 2026 against Find a Grave memorials, FreeBMD/GRO civil indexes, WikiTree, the Island Register, *Nos Origines*, the Ellingham tree, and published obituaries. Items marked "Uncertain" or "Not found" should be checked against primary records before being treated as final. If you spot an error, please open an issue or send a correction.

Photos are from Find a Grave contributors (credited on each image), from published obituaries, and from the original family tree screenshot.
