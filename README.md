# Secondary Indexing and Equality-Search Scalability in MongoDB

Code, results and execution evidence for a controlled experiment comparing MongoDB equality searches with and without a single-field secondary index (`order_item_id`) on collections of 10,000, 50,000 and 100,000 documents (SEG2102 Database Management Systems final assessment).

Authors: Lau Zheng Hao (23137771) and Ng Saey Hong (22052021).

## Repository contents

| Path | What it is |
|---|---|
| `MongoDB_Indexing.ipynb` | The complete experiment for Google Colab, saved with the outputs of the pilot and main runs used in the report: dataset download and checksum, validation, import into MongoDB Atlas, pilot run, main run, results tables and charts, and download of the results. |
| `Analysis_and_Figures.ipynb` | Checks the dataset and the saved results, and draws Figs. 2–10 of the report. It reads the saved files only, so it needs no Atlas account. |
| `figures/` | Figs. 2–10 as drawn by that notebook (300 dpi). |
| `results/run-20261117T105226-384259Z.zip` | The run folder as downloaded from Colab by notebook section 12 (SHA-256 `cd8d969d4e2657c5d96f8a2c4fc427f70664cbf0c7e93756c706831cb7db1828`). |
| `results/run-20261117T105226-384259Z/` | The files extracted from that ZIP: the complete output of the main run reported in the paper (details below). |
| `screenshots/` | Screenshots of the notebook's actual execution in Google Colab (see [Execution evidence](#execution-evidence)). |
| `requirements.txt` | The Python packages the notebook installs in section 1. |

Files in the run folder:

| File | Contents |
|---|---|
| `raw.csv` | All 1,440 timed queries: size, block, condition order, condition, workload, query key, latency (ms) and documents returned. |
| `summary.csv` | Median, mean, SD, minimum and maximum latency for each size, workload and condition (n = 120 each). |
| `comparison.csv` | Baseline vs. indexed medians, speedup and percentage latency reduction (Table II of the report). |
| `diagnostics.csv` | The 48 explain diagnostics: documents returned, documents examined, keys examined and server execution time. |
| `explain.json` | The full MongoDB explain output for those 48 diagnostics, including the winning query plan (COLLSCAN or IXSCAN + FETCH). |
| `environment.json` | Run settings, software versions (MongoDB 8.0.37, Python 3.13, PyMongo 4.20.0), random seed and SHA-256 fingerprints of the dataset and of each selected subset. |
| `*-latency.png`, `*-documents-examined.png` | The charts the notebook drew during the run. |

## How to run

The experiment runs in Google Colab against a MongoDB Atlas cluster. You need a Google account and a free MongoDB Atlas account.

1. **Prepare Atlas.** Create a free (M0) cluster and a database user with a password. In the cluster's *Connect → Drivers* dialog, copy the `mongodb+srv://...` connection string.
2. **Open the notebook in Colab.** Go to <https://colab.research.google.com/github/lauzhenghao1-byte/Database-Assignment/blob/main/MongoDB_Indexing.ipynb> and choose *Runtime → Change runtime type → CPU*. Run the sections in order, one cell at a time. Do not use *Run all*.
3. **Sections 1–3** install the packages, download `order_items.csv` (200,000 records) from the public Kaggle dataset, check its SHA-256 fingerprint and select the nested subsets with the fixed seed 2102. If the Kaggle download is refused, set `UPLOAD_CHECKED_CSV = True` in section 2 and upload the CSV yourself.
4. **Section 4** prints the Colab runtime's IP address. Add it under *Network Access* in Atlas before continuing.
5. **Section 5** connects to Atlas. Paste the connection string and then the password into the hidden prompts. You can instead store the connection string as a Colab secret named `MONGODB_URI`. No credentials are saved in the notebook.
6. **Sections 6–8** define the import, query and measurement code. They only define functions and print one example query.
7. **Section 9** imports 10,000 records and runs the pilot (2 blocks). **Section 10** shows the pilot results. Check that both conditions return the expected results and that the plans are COLLSCAN without the index and IXSCAN + FETCH with it.
8. **Section 11** runs the main experiment: 10,000, 50,000 and 100,000 documents, 4 alternating blocks, 30 successful and 30 absent-key queries per condition per block (1,440 timed queries and 48 diagnostics). It takes several minutes plus import time, then prints the summary and comparison tables and draws the latency and documents-examined charts.
9. **Section 12** downloads the run folder as a ZIP file.

Timings depend on the network and on the shared Atlas free tier, so a new run gives slightly different latencies. The documents-examined counts and the query plans should be identical.

## How to check the results and redraw the figures

Open <https://colab.research.google.com/github/lauzhenghao1-byte/Database-Assignment/blob/main/Analysis_and_Figures.ipynb> and choose *Runtime → Run all*. The notebook downloads the dataset from Kaggle and the saved run from this repository. It prints PASS or FAIL for each check and stops if one fails.

## Main results

Median client latency, n = 120 timed queries per condition (`comparison.csv`, Table II of the report).

| Documents | Hit: no index → index (ms) | Reduction | Miss: no index → index (ms) | Reduction |
|---|---|---|---|---|
| 10,000 | 195.70 → 190.71 | 2.55% | 195.68 → 190.65 | 2.57% |
| 50,000 | 216.29 → 190.63 | 11.87% | 216.16 → 190.58 | 11.83% |
| 100,000 | 241.84 → 190.39 | 21.28% | 241.51 → 190.31 | 21.20% |

Without the index, MongoDB examined every document (COLLSCAN). With it, a successful search examined one document and an absent-key search examined none (IXSCAN + FETCH). The indexed median was lower in all 24 block-level comparisons.

## Execution evidence

The screenshots in `screenshots/` were taken from the Google Colab notebook in which the experiment was executed. They show the saved cell outputs of that execution: the pilot run (`run-20261117T105023-290534Z`) and the main run reported in the paper (`run-20261117T105226-384259Z`), both on 17 November 2026. In screenshot 04 the Colab runtime's IP address is hidden.

| Screenshot | What it shows |
|---|---|
| [01](screenshots/01-section1-imports-and-python-runtime.png) | Package installation and imports; Python runtime 3.13.18. |
| [02](screenshots/02-section2-csv-download-checksum-verified.png) | Download of `order_items.csv` from Kaggle: "Original public CSV downloaded and checksum verified." |
| [03](screenshots/03-section3-validate-and-select-records.png) | Validation of all 200,000 records, fixed seed 2102, nested subsets of 10,000, 50,000 and 100,000. |
| [04](screenshots/04-section4-5-atlas-connection.png) | Connection through hidden prompts: "Connected to Atlas. MongoDB version: 8.0.37". |
| [05](screenshots/05-section6-import-code.png), [06](screenshots/06-section6-import-code-continued.png) | Import, verification and index-switching code; the separate experiment database is selected. |
| [07](screenshots/07-section7-equality-query-code.png) | The equality queries, the timer and the explain diagnostics; example query `{'order_item_id': 138784}`. |
| [08](screenshots/08-section8-measurement-code.png), [09](screenshots/09-section8-measurement-code-continued.png) | Measurement and statistics code: alternating blocks, warm-ups, CSV and JSON exports. |
| [10](screenshots/10-section9-pilot-run.png) | Pilot run on 10,000 documents (2 blocks): medians and the saved pilot folder. |
| [11](screenshots/11-section10-results-display-code.png) – [14](screenshots/14-section10-pilot-miss-charts.png) | Pilot results: summary, comparison and diagnostic tables, and charts. |
| [15](screenshots/15-section11-main-run-progress-and-medians.png) | Main run: all 160,000 records verified, every block completed, the six median comparisons, and the saved folder `run-20261117T105226-384259Z`. |
| [16](screenshots/16-section11-main-summary-and-comparison.png) | Main-run summary (n = 120 per condition) and comparison tables, saved as `summary.csv` and `comparison.csv`. |
| [17](screenshots/17-section11-main-diagnostics.png) | Main-run explain diagnostics (first 23 of 48 rows; all 48 are in `diagnostics.csv`): full collection examined without the index, one or zero documents with it. |
| [18](screenshots/18-section11-main-hit-charts.png), [19](screenshots/19-section11-main-miss-charts.png) | Main-run latency and documents-examined charts (saved in the run folder as `*-latency.png` and `*-documents-examined.png`). |
| [20](screenshots/20-download-evidence-cell.png) | Section 12, the cell that downloaded the run folder as `run-20261117T105226-384259Z.zip` (in `results/`). |

## Dataset

*Synthetic E-commerce Database (7 Tables)* by GenerateRealData on Kaggle, file `order_items.csv`, licensed CC BY 4.0: <https://www.kaggle.com/datasets/generaterealdata/synthetic-ecommerce-database>. The data are synthetic and contain no personal information.
