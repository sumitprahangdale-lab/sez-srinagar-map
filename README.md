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
| `project.json` | Optional. Your saved land use, edits and styles |

## Before you publish

A GitHub Pages site can be opened by anyone who has the address, and `layers.json` holds khasra numbers, ownership type and litigation khasras. Ask the project owner first.
