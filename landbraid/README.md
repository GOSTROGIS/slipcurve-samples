# Landbraid funnel data

Free public mirror of the Landbraid funnel catalogue, read by the SlipCurve Originals Landbraid funnel from `https://raw.githubusercontent.com/GOSTROGIS/slipcurve-samples/main/landbraid/data/catalog-map.json`.

- `data/catalog-map.json` is the CONSULTING catalogue with the CONSULTING draft entry files merged in (`data/funnel/catalogue-entries-draft.json` and `data/funnel/ckan-catalogue-entries-draft.json`).
- Its `dataFunnel` field names the GitHub Pages site of GOSTROGIS/CONSULTING2 and the folders it holds. The funnel reads every file in those folders from that site, so new CONSULTING2 data needs no copy here.
- Every other file is a copy, at the same path, of a file in GOSTROGIS/CONSULTING. Files of entries marked distributionRestricted are not copied. Each entry keeps its licence, attribution and source.
- Files under the CONSULTING2 folders that earlier builds copied here are no longer read.
- Built with `tools/gis/landbraid_mirror.py` in GOSTROGIS/SLIPCURVE. No GitHub Actions are used.
