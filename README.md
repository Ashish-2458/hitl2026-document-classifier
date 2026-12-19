# Scanned Document Classifier (HITL Project 2)

Semester project for **Human-in-the-Loop Machine Learning** (HSBI, WiSe 2026/27, Dr.-Ing. Marcos Baez).

We build a **human-assisted document classifier**: given the OCR text of a scanned business page, the model predicts its document type and helps decide which pages a person should label or review. The focus is not on the most accurate model but on how humans and the model should work together.

- **Data:** RVL-CDIP (via the course copy `abarsky/rvl_cdip_small`), 8 classes: advertisement, email, form, invoice, letter, news article, presentation, resume
- **Sample:** 300 pages per class (2,400 pages): 1,924 train / 235 validation / 241 test
- **Model:** OCR text (Tesseract) → TF-IDF → logistic regression (final: character n-grams)

## Team

- AshishKumar Maurya
- Yash Desai

## Deliverables

| # | Topic | Main notebook | Other key files | Status |
|---|---|---|---|---|
| **2** | **Human annotation and quality evaluation** | [annotation/annotation_quality.ipynb](annotation/annotation_quality.ipynb) | [annotation specification](annotation/annotation_specification.md) · [findings](annotation/findings.md) · [Label Studio interface (v2)](annotation/v2_main/label_studio_config_v2.xml) · [exports](annotation/exports/) | submitted |
| 1 | Active learning | [active_learning.ipynb](active_learning.ipynb) | – | submitted |
| 0 | Baseline | [Baseline_01.ipynb](Baseline_01.ipynb) | – | background |

## Deliverable 2: Human annotation and quality evaluation

**Main notebook:** [annotation/annotation_quality.ipynb](annotation/annotation_quality.ipynb) · **Annotation specification:** [annotation/annotation_specification.md](annotation/annotation_specification.md) · **Findings:** [annotation/findings.md](annotation/findings.md)

- **Task:** label the document type of a scanned page (8 RVL-CDIP classes + *Cannot determine*, optional "not sure" flag) in Label Studio, from the page image only
- **Pilot (guidelines v1):** 6 pages × 5 annotators → revised guidelines (v2): new rules (press releases, forms with amounts, advertorials), rotate button, more visible flag
- **Main round (v2):** 24 pages (clear, boundary and near-empty OCR pages, 3 control items) × 3 annotators, one Label Studio project with 3 annotations per task (course script `configure_lstudio.py`)
- **Interface:** [annotation/v2_main/label_studio_config_v2.xml](annotation/v2_main/label_studio_config_v2.xml) · instructions: [annotation/v2_main/label_studio_instructions_v2.html](annotation/v2_main/label_studio_instructions_v2.html) · exports: [annotation/exports/](annotation/exports/)

| Measure | Main round |
|---|---|
| Accuracy against RVL-CDIP | 0.57 (pilot: 0.33) |
| Fleiss' κ (3 annotators) | 0.42 |
| Control items correct | 0/3, 3/3, 1/3 |
| Majority vote accuracy (21 of 24 pages decided) | 0.67 |

**Conclusion:** human labels reproduce the RVL-CDIP reference only moderately. The hardest classes follow dataset conventions rather than appearance (presentation, resume, form vs. invoice), and high agreement can still be wrong. Pages where annotators disagree are natural candidates for human review in the final system.

### How to run (Deliverable 2)

**Requirements:** Python 3.10 or newer, Git. All data the notebook needs is in the repository: the raw Label Studio exports (`annotation/exports/`) and the reference labels of the selected pages (`annotation/reference_labels.csv`). It runs in a few seconds.

```bash
git clone https://github.com/Ashish-2458/hitl2026-document-classifier.git
cd hitl2026-document-classifier
pip install pandas scikit-learn matplotlib statsmodels jupyter
jupyter lab
```

Open `annotation/annotation_quality.ipynb` and run Kernel → Restart and Run All (kernel **Python 3**).

To repeat the annotation itself: select the pages with `annotation/annotation_prepare.ipynb` (needs the full data set-up at the end of this README, on the yourAI cluster), create a Label Studio project with `annotation/v2_main/label_studio_config_v2.xml` and the instructions in `annotation/v2_main/label_studio_instructions_v2.html`, set *Annotations per task* to 3 with the course script `scripts/configure_lstudio.py`, and export the results as JSON.

## Deliverable 1: Active learning

**Main notebook:** [active_learning.ipynb](active_learning.ipynb)

- **Setup:** 160 initial labels (20 per class), 10 rounds × 40 pages (budget 400 → 560 labels), simulated oracle, character n-gram TF-IDF + logistic regression, validation macro-F1, 5 seeds
- **Strategies:** random, uncertainty (least confidence), diversity (farthest-first), representativeness (relative representativeness)

| Strategy | Macro-F1 after 560 labels (mean ± std, 5 seeds) | Beats random (seeds) |
|---|---|---|
| Least confidence | 0.682 ± 0.017 | 4 / 5 |
| Random | 0.671 ± 0.017 | – |
| Farthest-first | 0.659 ± 0.023 | 2 / 5 |
| Representative | 0.651 ± 0.026 | 2 / 5 |
| *All 1,924 labels (reference)* | *0.726* | |

**Conclusion:** uncertainty sampling is slightly better than random only late in the process, and the gain is within the run-to-run variability. Diversity and representative sampling are worse than random because they select pages with empty or very short OCR text. For this task, handling pages without usable text matters more than the acquisition strategy.

### How to run (Deliverable 1)

**Requirements:** Python 3.10 or newer, Git. The notebook only needs our prepared data (`data/prepared/rvl_cdip_small_300/dataset.csv`, 2.6 MB: OCR text, label and split of the 2,400 pages), so **no dataset download and no OCR are required**. It runs in about 10 minutes.

```bash
git clone https://github.com/Ashish-2458/hitl2026-document-classifier.git
cd hitl2026-document-classifier
pip install pandas scikit-learn matplotlib jupyter
jupyter lab
```

Open `active_learning.ipynb` and run Kernel → Restart and Run All. The notebook was saved with our course kernel (`HITL Course`); if Jupyter asks for a kernel, choose **Python 3**.

**Notes on reproducibility**

- All sampling and experiments use fixed seeds (42–46).
- The data is the same as ours, so the initial model, the first batches and random sampling reproduce exactly. With a different scikit-learn version, small numerical differences can change which pages the other strategies select in later rounds, so their final scores may differ by about ±0.01 (the conclusions stay the same).

## Repository structure

```text
hitl2026-document-classifier/
├── README.md
├── Baseline_01.ipynb          # baseline: exploration, evaluation, error analysis, improvement
├── active_learning.ipynb      # Deliverable 1: active-learning experiment
├── annotation/                # Deliverable 2: human annotation
│   ├── annotation_specification.md   # task, labels, rules, change log (v1 → v2)
│   ├── findings.md                   # what the pilot and main round taught us
│   ├── annotation_quality.ipynb      # quality evaluation (main notebook)
│   ├── annotation_prepare.ipynb      # selection of the 30 pages
│   ├── reference_labels.csv          # RVL-CDIP labels of the selected pages
│   ├── v1_pilot/, v2_main/           # Label Studio interface (XML) and instructions
│   └── exports/                      # raw Label Studio exports (pilot + main round)
└── data/prepared/rvl_cdip_small_300/
    └── dataset.csv            # OCR text, label and split of our 2,400 pages
```

## Baseline results

| Model | Validation macro-F1 | Test macro-F1 |
|---|---|---|
| Majority class (trivial) | 0.027 | – |
| Word n-grams (starter baseline) | 0.682 | 0.732 |
| Character n-grams (final) | 0.726 | 0.758 |

Main findings: OCR text amount varies strongly by class; *presentation* is the weakest class (ambiguous label); picture-like pages (e.g. advertisements) contain little text; the model is less confident on wrong predictions.

## Full set-up: recreate the data from scratch

The baseline notebook also displays page images, which are not included here. To run it, or to recreate the data from scratch, follow the steps below.

Our notebooks use the data-preparation script and the conda environment from the course repository [mbaezpy/hsbi-hitl-2026](https://github.com/mbaezpy/hsbi-hitl-2026). We ran everything on the yourAI cluster; the steps below also work on a local machine with Linux, macOS or Windows (WSL or Git Bash).

**Requirements:** Git, Miniconda/Anaconda, Tesseract OCR, about 5 GB of free disk space.

### 1. Get both repositories

```bash
git clone https://github.com/mbaezpy/hsbi-hitl-2026.git
git clone https://github.com/Ashish-2458/hitl2026-document-classifier.git

# copy our notebooks next to the project starter code
cp hitl2026-document-classifier/*.ipynb hsbi-hitl-2026/project_baselines/project_02/
cd hsbi-hitl-2026
```

### 2. Environment

```bash
# creates the conda environment "hitl-course" and a Jupyter kernel "HITL Course"
bash scripts/install_env.sh
conda activate hitl-course
python -m pip install pytesseract
```

Install the Tesseract OCR engine (with English language data):
- Ubuntu/Debian: `sudo apt-get install tesseract-ocr tesseract-ocr-eng`
- macOS: `brew install tesseract`
- Windows: installer from [UB Mannheim Tesseract](https://github.com/UB-Mannheim/tesseract/wiki), then add it to `PATH`
- yourAI cluster: already installed (`module load miniconda3 && conda activate hitl-course`)

### 3. Data (full dataset and images, not included in this repository)

```bash
# download the course copy of RVL-CDIP (40,000 pages)
python scripts/download_dataset.py "abarsky/rvl_cdip_small" "data/rvl_cdip_small"

# sample 300 pages per class and run OCR (about 1 hour)
python project_baselines/project_02/scripts/prepare_rvl_cdip_small.py --examples-per-class 300 --seed 42 --tesseract-lang eng --output project_baselines/project_02/data/prepared/rvl_cdip_small_300
```

This creates `project_baselines/project_02/data/prepared/rvl_cdip_small_300/dataset.csv` (OCR text, label, split) and the page images.

### 4. Run the notebooks

```bash
cd project_baselines/project_02
jupyter lab
```

Open the notebooks, select the kernel **HITL Course**, and run Kernel → Restart and Run All.

- `Baseline_01.ipynb`: data exploration, baseline evaluation, error analysis, character n-gram improvement
- `active_learning.ipynb`: active-learning experiment (5 seeds × 4 strategies, about 9 minutes on the cluster)

**Note:** the sampling and the experiments use fixed seeds. A different Tesseract version can produce slightly different OCR text, so numbers may differ slightly from the outputs saved in the notebooks.
