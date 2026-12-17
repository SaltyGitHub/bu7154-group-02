# BU7154 Group 02 — Airbnb review counts in London and Barcelona

This repository contains the two executed notebooks supporting the Group 02 report for Foundations of Business Analytics. The analysis uses the 17 September 2026 Inside Airbnb snapshot and the final expanded sentiment run from 13 December 2026. Cumulative review counts are a proxy for booking activity. The fitted models estimate associations.

## Notebooks

| City | Executed notebook | Listings in Model A | Listings in final Model B |
| --- | --- | ---: | ---: |
| London | [London analysis](notebooks/BU7154%20Group%2002%20London%20fresh%20VADER.ipynb) | 50,000 | 38,308 |
| Barcelona | [Barcelona analysis](notebooks/BU7154%20Group%2002%20Barcelona%20sentiment%20expansion.ipynb) | 15,236 | 11,846 |

Each notebook contains the analysis code and saved outputs for its city. The two compressed input files are in the [data folder](data/). Cell 18 presents the final expanded-sample Model B. The sensitivity section compares expanded scoring, the initial translation sample and English-only scoring. It reports fits for all eligible listings under each rule and separate fits on the same listings. The verification section compares six Model B fits per city with the archived estimates and exports the results as a ZIP.

Both notebooks retain listings with missing host tenure and use the median tenure. These cases come from just one host in each city, so the models omit the missing-tenure indicator. The Barcelona reference estimates were refitted on 17 December using the original input rows. The London reference estimates are unchanged. London Cell 9 documents the Mornington Hotel example and includes an optional check against the private source files.

## Run the analysis

**Google Colab.** Download a notebook from the table, upload it to Colab, choose a CPU runtime and select **Run all**. The first code cell installs `statsmodels` if needed. The notebook automatically downloads its input file from a pinned GitHub commit if the file is unavailable locally.

**Local Jupyter.** Clone or download the whole repository so the `notebooks/` and `data/` folders stay together. The notebooks were verified with Python 3.12. From the repository root, install the pinned analysis dependencies and launch Jupyter.

```sh
python -m pip install -r requirements.txt
python -m pip install notebook
jupyter notebook
```

Open either file in `notebooks/` and run all cells from the first cell. The verification cell prints the results ZIP path, also available as `output_file`.

The loader verifies the input file's SHA-256 checksum. The default run uses pseudonymised numeric listing variables and previously computed VADER review scores to rebuild listing-level sentiment measures and refit the models. The source-text audit cells require the group's separate source files. Translation and original text scoring were completed upstream.

## Data attribution

The input files contain derived data with replacement identifiers from the London and Barcelona snapshots dated 17 September 2026. [Inside Airbnb](https://insideairbnb.com/get-the-data/)
