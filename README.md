# FlyRank · Search ranking experiments

[Explore the deliverables](#what-you-get) · [Explore the transcript study](#human-transcript-coding-status-study) · [See related projects](#consolidated-projects)

**Applied Search Intelligence: Google Search Ranking & Discoverability**

This internship project explores which page features help predict search visibility. The starter pipeline runs on a small **anonymized** slice of real FlyRank search data. No credentials,
no private client data, no setup headaches.

> **New here?** Two reads: **[SETUP.md](SETUP.md)** (GitHub, Colab, and data access — ten
> minutes, with every silent pitfall flagged), then **[GUIDE.md](GUIDE.md)** (every file
> explained, what to edit vs. leave alone, and where your own work goes — five minutes).

---

![FlyRank quick reference showing how to run the sample pipeline](docs/previews/quick-reference.jpg)

*Quick reference · Save [the interactive guide](docs/previews/guide.html) and open it locally to copy the example. Follow the setup steps below first.*

## Reproduce the search experiment

```mermaid
flowchart LR
    A["Anonymized pages"] --> B["Features"] --> C["Baseline score"]
    C --> D["Model comparison"]
    style A fill:#16324f,stroke:#16324f,color:#fff
    style C fill:#d1fae5,stroke:#0f766e,color:#134e4a
```

Open the first notebook below to inspect the sample. Then run the local pipeline and compare its outputs with the baseline before changing any features. The larger warehouse has separate access requirements.

## Quickstart

The fastest path is Google Colab (one click, zero install). Open Notebook 1 and run all cells:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minagayid/flyrank/blob/main/notebooks/01_first_look_and_discovery.ipynb)
 **Week 1 — Run it, then discover a real truth yourself**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minagayid/flyrank/blob/main/notebooks/02_your_first_readable_model.ipynb)
 **Week 2 — The model is just a rule you can read**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minagayid/flyrank/blob/main/notebooks/03_working_with_the_full_release.ipynb)
 **Weeks 3+ — The full release (~79M rows) via DuckDB, no download needed** — hosted at
 [`FlyRank/internship-warehouse`](https://huggingface.co/datasets/FlyRank/internship-warehouse) (gated: request access + accept the data-use terms, approval is required)

### Prefer local?

```bash
git clone https://github.com/minagayid/flyrank.git
cd flyrank
python -m venv .venv
source .venv/bin/activate  # PowerShell users can run .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python scripts/run_all.py
```

The pipeline runs on the bundled sample. Inspect `outputs/summary.json` for the row count, best model and links to generated outputs.

---

## Human transcript coding-status study

The genetics extension is in [`notebooks/04_ncbi_human_transcript_coding_status.ipynb`](notebooks/04_ncbi_human_transcript_coding_status.ipynb). It uses current NCBI RefSeq human RNA data, a gene-grouped held-out split, baseline and k-mer models, and transcript-level biological error analysis.

[Open Notebook 4 in Google Colab](https://colab.research.google.com/github/minagayid/flyrank/blob/main/notebooks/04_ncbi_human_transcript_coding_status.ipynb)

## What you get

| Path | What it is |
|---|---|
| `notebooks/` | Week 1–2 **first-win notebooks** (Colab-ready). Start here. |
| `scripts/01–05` + `run_all.py` | The runnable reference pipeline: prepare → baseline → train → evaluate → PDF. |
| `data/raw/content_refresh_anonymized.csv` | The anonymized starter dataset (~30k pages). |
| `outputs/` | Example outputs so you can see the **target shape** (`model_report.md`, `refresh_queue_sample.csv`, `charts/`). |
| `work/` | **Your space.** Lane experiments and your capstone live here — see `work/README.md`. |
| `docs/` | The core docs + the data dictionary (see below). |

### Read these (in `docs/`)

1. **`ml-core-foundation-framework.md`** — the first-principles map of ML as a whole system. The backbone of the live sessions.
2. **`ml-intern-dataset-and-lane-guide.md`** — how to use the data safely, the capstone workflow, and the analysis "lanes" you can pick from.
3. **`intern-free-tooling-guide.md`** — the zero-budget tool stack (Python, Colab, free AI assistants). You never need to pay for anything.
4. **`data-dictionary.md`** — all 44 columns: meaning, scale, and gotchas. Keep it open while you work.

---

## The pipeline (what `run_all.py` does)

```text
01_prepare_features.py   clean + build the feature vector, define the label
02_baseline_score.py     a transparent hand-rule "fix this first" score
03_train_model.py        logistic regression, decision tree, random forest (client holdout with a row-split fallback)
04_evaluate_and_export.py  ranked queue + charts + Markdown report
05_build_pdf_report.py   a shareable PDF summary
```

Earlier static Precision@50 comparisons have been withdrawn because their saved artifacts do not
carry a verifiable dataset, split, seed, and code-run lineage. A fresh run records SHA-256
fingerprints for the feature data, baseline data, and reporting code together with the random seed
and split strategy. The evaluation and PDF steps stop unless that provenance is complete and
internally consistent. Review the dataset scope and run before sharing generated metrics.

Training uses a client-level holdout when both label classes are present in both groups. If the grouped
split cannot meet that condition, it falls back to a stratified row split; that fallback does not test
generalization to unseen clients, and the generated report labels it explicitly.

**Teaching point:** the model is the capstone, but the *workflow* is the lesson —
`problem framing → data cleaning → baseline → first model → evaluation → explainable recommendation`.

---

## Data safety (read `DATA_USE.md`)

- Only the small **anonymized** CSV ships here — no client names, domains, URLs, titles, or keywords.
- **Never** add raw private client data to this repo or your fork. Need more data? Request an approved
  release from your mentor — never export it yourself.
- Don't paste client data into third-party AI tools.
- Frame every result as **observed / measured / directional / decision-support** — never
  "I predicted Google's algorithm."

The `.gitignore` blocks datasets by default, and CI fails any commit that includes a dataset.

---

## Assignment resources

See [SETUP.md](SETUP.md) for the original internship workflow and [skills/README.md](skills/README.md) for the project instructions. Keep the source data out of Git history.

*Track leads: Mirza Ašćerić (ML) · Hole (data engineering). Code under MIT (see `LICENSE`); data under `DATA_USE.md`.*

## Consolidated projects

The related FlyRank capstones are grouped under [`projects/`](projects/). See the [project index](CONSOLIDATED_PROJECTS.md) for project locations and preserved histories.
