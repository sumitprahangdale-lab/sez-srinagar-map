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
| `subdivisions.html`, `subdivisions.js` | The **Zone plan** section: whole site, zone, land use and subdivision, with details at each level. It works on its own too |
| `subdivisions.json` | Its data: 45 subdivisions, roads, streams, contours, slope of 40° and above (UTM zone 44N, decimetres from 280000 E, 3343000 N) |
| `newzone.html`, `newzone.js`, `newzone.json`, `newzone-slope.json`, `newzone-owner.json`, `newzone-edit.js`, `newzone-sketch.js`, `newzone-grid.json`, `clipper.js` | The **New zone map** in the Zone plan menu: 75.80 ha, from the final layer "F_Zoning with Roads and Streams" of 29 December 2026. Edit mode with sketch layers and full screen, ownership from khasra_details, land use tables, developable and leasable land, five slope classes, phase filter. Land to be acquired is part of the parcel it lies in. Buildable land there is below 40°, without roads and streams |
| `newzone-edit.js`, `newzone-sketch.js`, `newzone-grid.json`, `clipper.js` | Edit mode of the new zone map. Edits stay in the browser. To publish them, press **Edit > Save as file** and upload the file `newzone.json` here, in place of the old one. `clipper.js` is Clipper 6.4.2 by Angus Johnson, Boost Software License 1.0 |
| `project.json` | Optional. Your saved land use, edits and styles |

## Zone plan

Open the tab **Zone plan**. Choose Land use, Zone and Subdivision at the top, or tap the map. The address keeps the selection and the area, for example `subdivisions.html#2/A1-P1&a=72.412` or `subdivisions.html#&u=Parking`.

- **76.29 ha | 72.412 ha** changes the figures, not the map. For 72.412 ha each zone area is divided by 1 + its percentage (Zone 1 10.8%, Zone 2 4.1%, Zone 3 12.1%, Zone 4 2.0%), then all zones are multiplied by one factor so the total is exact. Everything inside a zone is reduced in the same proportion.
- The outlines on the map add up to 76.82 ha, the khasra records to 76.29 ha. The figures for 76.29 ha use the map outlines.
- **Land use** highlights one use in all zones. Narrow it by zone and subdivision.
- **Print / Export** makes one sheet of the current selection: A4 or A3, PDF (vector) or PNG, with or without the table. The layers that are switched on are printed.
- Built-up area, population, parking and infrastructure follow the Excel "SEZ Srinagar final calculation with Phase 2": developable land below 40° × FAR, SP 7:2026 occupant loads, average of the smallest and largest FAR for infrastructure, Uttarakhand parking norm on 4 levels. The rules are in `RULE` in `subdivisions.js`, the reduction in `red` and `target` in `subdivisions.json`.
- Phase 2 has no fill, only hatching in the colour of its zone.
- **Slope 40° and above** is for display. Slope shares come from the 4 m slope grid. Buildable is land below 30° without roads, streams and buffers.

## Sources

The cable car line and power line strips are traced from the draft SMEC map SMEC/UIIDB/SRN/MAP/019, October 2026.

## Before you publish

A GitHub Pages site can be opened by anyone who has the address, and `layers.json` holds khasra numbers, ownership type and litigation khasras. Ask the project owner first.
