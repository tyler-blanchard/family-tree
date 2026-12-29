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

- **Family tree** — opens in **Direct line** focus mode: Tyler and his 47 direct ancestors only, with cameo portraits. Every card that has known siblings shows a **＋ N siblings** pill — click it to add that family's brothers and sisters beside the ancestor; click again to hide them. The **Everyone** toggle shows all 145 relatives at once. Click anyone for dates, places, parents, marriages, children, confidence and sources. Drag to move; pinch or Ctrl/⌘-scroll to zoom.
- **Family lines** — a summary of each line: Blanchard; the Acadian in-laws (Doucet, Gallant, DesRoches); Snyder & Fennell; McDougall & Mornington; and the Goulet step-family.
- **Stories** — six short histories: the sinking of the *Despatch* in 1835, the stone at St. Anthony's, Jeremie's two marriages, Martha and Charlotte at Mill Road, Plumstead to Hamilton, and the Ontario Snyders and Fennells.
- **Pictures** — a gallery of every real image in the file: six portraits (Jeremie Blanchard, Domitilde Gallant, Adoline Gallant, Ignace Gallant, Domithilde Doucet/Buote, J. Henri Blanchard), a Gallant family gathering, gravestones and newspaper notices, each with its caption, credit and clickable people. Click any picture to enlarge it.
- **People** — the full list of 150 people (the 76 on the original tree, 73 siblings of ancestors added from the records, and Adoline Gallant) with search and filters.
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
- `tree` — the `focus` (direct ancestors) and `all` (everyone) sets used by the focus mode; the chart layout is computed from each person's `father`, `mother` and `spouses`.

To add a portrait photo for anyone who hasn't got one yet: save it as `photos/portraits/<person-id>.jpg` (e.g. `photos/portraits/michel.jpg`), then either set that person's `portrait` field to the path or add `"<id>": "photos/portraits/<id>.jpg"` to `meta.portraits` in the data — the photo then replaces the illustrated cameo on their tree card, People row and profile. Person ids are listed in `people`.

## A note on accuracy

Facts were checked on 29 December 2026 against Find a Grave memorials, FreeBMD/GRO civil indexes, WikiTree, the Island Register, *Nos Origines*, the Ellingham tree, and published obituaries. Items marked "Uncertain" or "Not found" should be checked against primary records before being treated as final. If you spot an error, please open an issue or send a correction.

Photos are from Find a Grave contributors (credited on each image), from published obituaries, and from the original family tree screenshot.
