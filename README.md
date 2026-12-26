# SEZ Srinagar map studio

Interactive map of the Dharmarth Puri project area: zoning, ownership, slope, land use, areas, khasra list and map printing. It runs in the browser, with no server.

## Put it online with GitHub Pages

1. Create a new repository on GitHub, for example `sez-srinagar-map`.
2. Choose **Add file > Upload files** and drop in all the files from this folder: `index.html`, `app.js`, `layers.json`, `README.md`.
3. Press **Commit changes**.
4. Open **Settings > Pages**. Under **Branch** choose `main` and `/ (root)`, then press **Save**.
5. After a minute or two the page is at `https://sumitprahangdale-lab.github.io/sez-srinagar-map/`.

## Show your own changes to everyone

Changes made on the page are kept only in the browser of the person who made them. To publish yours:

1. On the page, open **Start > Files and backup > Save a backup**.
2. Rename the file to `project.json`.
3. Upload it to this repository, next to `index.html`.

Visitors then start from your version. To replace it, upload a new `project.json`.

## Files

| File | Content |
|---|---|
| `index.html` | Page and styles |
| `app.js` | The tool |
| `layers.json` | Map layers and attributes (WGS 84 / UTM zone 44N, offsets in decimetres from 280000 E, 3343000 N) |
| `parcels.html` | The **Parcel plan** section: parcels, land use balance, cut and combine, and map export by zone, land use, green area and parcel. It works on its own too |
| `subdivisions.html`, `subdivisions.js` | The **Zone plan** section: whole site, zone, subdivision and parcel, with details at each level. It works on its own too |
| `subdivisions.json` | Its data: 31 subdivisions, 110 parcels, roads, streams, contours, slope of 40° and above (UTM zone 44N, decimetres from 280000 E, 3343000 N) |
| `parcel_links.csv` | Which subdivision each parcel lies in, and the parcels that cross a boundary |
| `project.json` | Optional. Your saved land use, edits and styles |

## Zone plan

Open the tab **Zone plan**. Choose Zone, Subdivision and Parcel at the top, or tap the map. The address keeps the selection, for example `subdivisions.html#2/A1-P1`.

- The map has no subdivision or parcel labels. Names, numbers, phases and areas are in the dropdowns, the details panel and the legend.
- **Slope 40° and above** is the classes 40–45° and Above 45° of the slope layer in `layers.json`, clipped to the site. It is for display only: no figure uses it.
- Areas come from the geometry in UTM 44N. Slope shares come from the 4 m slope grid.
- Buildable is land below 30° without roads, streams and buffers. 30–35° is limited construction, 35–45° is green, 45° and above is protected green.
- Maximum footprint is 40% of buildable land. Built-up area is the lower of FAR and 3 floors, both taken from the Parcels tab. Uses without a FAR show "Not set".

## Parcel plan

Open the tab **Parcels**. Tap a parcel to see its land use percentages or change its function. Under **Print and export maps**, tick zones, land uses, green areas or parcels and save them as one PDF, as images or as SVG. Changes are kept in the visitor's own browser.

The cable car line and power line strips are traced from the draft SMEC map SMEC/UIIDB/SRN/MAP/019, October 2026.

## Before you publish

A GitHub Pages site can be opened by anyone who has the address, and `layers.json` holds khasra numbers, ownership type and litigation khasras. Ask the project owner first.
