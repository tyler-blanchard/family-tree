# Blanchard–Snyder Family Tree

An interactive, sourced family tree for the Blanchard and Snyder families — eight generations from Prince Edward Island, London and rural Ontario to Grimsby, Hamilton and today.

**Live site:** https://tyler-blanchard.github.io/family-tree/

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The whole website: layout, styles, logic and the family data (in the `<script id="ft-data" type="application/json">` block). No build step, no dependencies besides Google Fonts. |
| `photos/` | Photos used on the site: portraits in `photos/portraits/`, the Blanchard and LaFrance stones, a Gallant family group, the J. Henri Blanchard family photograph, the 1835 *Despatch* newspaper notice, the 1939 obituary, the McDougall / Ivy May / Zena markers in Hamilton, and the original tree screenshot. |
| `README.md` | This file. |

## What the site does

- **Family tree** — opens in **Direct line** focus mode: Tyler and his 47 direct ancestors only. Real portraits appear where they survive; for everyone else a related picture (gravestone, obituary, family photograph) is shown, labelled “related”. Every card that has known siblings shows a **＋ N siblings** pill — click it to add that family's brothers and sisters beside the ancestor; click again to hide them. The **Everyone** toggle shows all 149 relatives at once. Click anyone for dates, places, parents, marriages, children, confidence and sources. Drag to move; pinch or Ctrl/⌘-scroll to zoom.
- **Family lines** — a summary of each line: Blanchard; the Acadian in-laws (Doucet, Gallant, DesRoches); Snyder & Fennell; McDougall & Mornington; and the Goulet step-family.
- **Stories** — six short histories: the sinking of the *Despatch* in 1835, the stone at St. Anthony's, Jeremie's two marriages, Martha and Charlotte at Mill Road, Plumstead to Hamilton, and the Ontario Snyders and Fennells.
- **Pictures** — a gallery of every real image in the file (52 photos): six portraits, a Gallant family gathering, gravestones, obituaries, death registrations and newspaper notices, each with its caption, credit and clickable people. Click any picture to enlarge it.
- **Map** — an interactive map of 68 places and 32 journeys from Brittany, Ireland and London to Prince Edward Island, Ontario and out west, with symbol markers (birth, marriage, death, home, port, event), a legend, region zoom buttons, clickable place details and traceable journey routes. A **Filter by parent** control narrows the map and journey list to Tyler's father's side (Michel Blanchard), mother's side (Colleen Snyder / McDougall), or all sides; places and journeys linked to both parents stay visible in either view. Every marker and route opens a detail card below the map, and each **legend item is a button** that shows or hides that kind of place or journey (with counts), combinable with the parent filter. Every place and journey now carries its sources.
- **Cousins & relatives** — the People tab includes a relationship filter (Direct line · Aunts, uncles & siblings · Cousins) and now holds 370 people, including 217 cousins and descendants of the ancestors’ siblings and of Jeremie Blanchard's other children (added in December 2026 from obituaries, La Voix acadienne, Find a Grave and published genealogies).
- **People** — the full list of 370 people (the original tree, the siblings of ancestors, and their descendants — cousins of every degree) with search and line/relationship filters.
- **Sources & method** — how everything was checked, the confidence scale, corrections to the original tree, open questions, and every source.

## Confidence labels

| Label | Meaning |
| --- | --- |
| **Confirmed** | Supported by a record or primary source (headstone photo, death registration, GRO index entry, obituary). |
| **Secondary sources** | Two or more independent compilations agree (Find a Grave, WikiTree, published genealogies). |
| **Uncertain** | Sources conflict, or the link is an inference (marked in the person's notes). |
| **Not found** | No public record located. |

## Privacy

Living family members are shown only with what appears in the family tree, published obituaries and family knowledge (name, birth year, city, marriages/children where published). Public research avoided social media, people-search sites and contact details; no photos of living people are used. The page carries a `noindex` tag so search engines skip it.

## Editing the data

Everything is in `index.html`. Search for `<script id="ft-data" type="application/json">` — it is a single JSON object:

- `people` — one record per person (`born`, `died`, `bornPlace`, `diedPlace`, `burial`, `father`, `mother`, `spouses`, `children`, `bio`, `flags`, `sources`, `photos`, `conf`).
- `sources` — every source URL keyed by id.
- `photos` — photo files and captions.
- `lines`, `stories`, `corrections`, `gaps`.
- `tree` — the `focus` (direct ancestors) and `all` (everyone drawn on the chart) sets; `map` — places, journeys and the simplified land outline; the chart layout is computed from each person's `father`, `mother` and `spouses`.

To add a portrait photo for anyone who hasn't got one yet: save it as `photos/portraits/<person-id>.jpg` (e.g. `photos/portraits/michel.jpg`), then either set that person's `portrait` field to the path or add `"<id>": "photos/portraits/<id>.jpg"` to `meta.portraits` in the data — the photo then replaces the illustrated cameo on their tree card, People row and profile. Person ids are listed in `people`.

## A note on accuracy

Facts were checked on 29 December 2026 against Find a Grave memorials, FreeBMD/GRO civil indexes, WikiTree, the Island Register, *Nos Origines*, the Ellingham tree, and published obituaries. Items marked "Uncertain" or "Not found" should be checked against primary records before being treated as final. If you spot an error, please open an issue or send a correction.

Photos are from Find a Grave contributors (credited on each image), from published obituaries, and from the original family tree screenshot.
