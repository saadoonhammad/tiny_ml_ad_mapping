# TinyML Anomaly Detection on Edge Devices: Updated Systematic Literature Mapping

Data and code for the paper *"TinyML for Anomaly Detection on Resource-Constrained IoT Devices: An Updated Systematic Literature Mapping"* (IoTBDS 2027, under review).

The mapping covers 94 studies on ML/DL anomaly detection running on physical edge devices, retrieved from IEEE Xplore, Scopus, ACM Digital Library and Web of Science up to 20 July 2026.

## Contents

| Folder | Content |
|---|---|
| `data/raw/` | Search strings and per-database record counts (no full database exports, see Licensing) |
| `data/screening/` | Deduplicated pool (649 records) with title/abstract and full-text decisions |
| `data/extraction/` | Extraction form for the 94 included studies and the canonical tag tables |
| `notebooks/` | Cleaning, deduplication, tagging and chart notebooks |
| `figures/` | Figures used in the paper |

## Selection flow

1,218 records retrieved -> 213 non-study records removed -> 1,005 -> 356 duplicates removed -> 649 screened -> 521 excluded on title/abstract -> 128 full texts -> 35 excluded -> 93 included + 1 added from the earlier mapping = 94 studies.

## Reproducing the results

```bash
pip install -r requirements.txt
jupyter lab notebooks/
```

Run the notebooks in numerical order. Paths are relative to the repository root.

## Citation

See `CITATION.cff`. The archived version has a Zenodo DOI (badge added after the first release).

## Licensing

- Code: MIT (see `LICENSE`).
- Data produced by the authors (screening decisions, extraction form, tags): CC BY 4.0.
- Bibliographic records exported from Scopus, Web of Science, IEEE Xplore and ACM are subject to the providers' terms and are not redistributed. Studies are identified by DOI and title so the records can be retrieved from the original databases.
