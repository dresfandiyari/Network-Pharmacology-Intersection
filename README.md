# Network-Pharmacology-Intersection
A Python CLI pipeline for identifying synergistic hub genes and visualizing 3-way drug-disease target intersections in Network Pharmacology.
# Step 3: Network Pharmacology Hub Gene Intersection Engine

### Object-Oriented Three-Way Set Algebra for Synergistic Target Discovery

<p align="center">
  <img src="https://img.shields.io/badge/python-3.9%2B-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Open%20Source-Yes-brightgreen.svg" alt="Open Source">
  <img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.XXXXXXX-blue.svg" alt="DOI">
  <img src="https://img.shields.io/badge/code%20style-PEP8-orange.svg" alt="Code Style">
</p>

<p align="center">
  <em>A production-grade, fully object-oriented CLI tool for identifying synergistic hub genes between two pharmacological agents and a disease/phenotype context, built for Network Pharmacology research pipelines.</em>
</p>

---

## Overview

In **Network Pharmacology**, establishing the mechanistic basis for drug synergy requires more than correlative observation — it demands rigorous, reproducible **set-theoretic evidence** that two compounds converge on a shared biological signaling axis relevant to a specific disease or tissue context.

This tool implements **Step 3** of a multi-stage Network Pharmacology pipeline: the **three-way intersection** (A ∩ B ∩ C) of:

- **Set A** — Predicted/validated gene targets of **Drug A**
- **Set B** — Predicted/validated gene targets of **Drug B**
- **Set C** — Disease-, phenotype-, or tissue-associated target genes

The genes surviving this strict intersection are the **putative synergistic hub genes** — the molecular nodes most likely to mediate a combinatorial pharmacological effect. These hub genes are immediately exportable in a format compatible with the **STRING Protein–Protein Interaction (PPI) database**, enabling seamless continuation into network topology analysis, centrality scoring (degree, betweenness, closeness), and downstream GO/KEGG enrichment.

Rather than relying on ad-hoc spreadsheet manipulation — a common and error-prone practice in bioinformatics workflows — this tool encodes the entire procedure as a **deterministic, auditable, and version-controllable software artifact**, suitable for inclusion in the Methods section of a Q1 peer-reviewed manuscript.

---

## Key Features

| Category | Description |
|---|---|
| **Automated Data Sanitization** | Strips whitespace, removes null/blank entries, deduplicates, and normalizes gene symbol case to reconcile heterogeneous exports from SwissTargetPrediction, STRING, and Enrichr. |
| **Rigorous Set Algebra** | Implements exact three-way intersection logic (A ∩ B ∩ C) with fully isolated, independently unit-testable mathematical operations — decoupled from I/O and visualization. |
| **Publication-Ready Graphics** | Renders a proportional, 3-set Venn diagram via `matplotlib-venn`, exported at **300 DPI** in **TIFF** or **PNG** — meeting standard figure-resolution requirements for Q1 journal submission. |
| **STRING Database Compatibility** | Exports a single-column, index-free `.csv` of intersecting hub genes, ready for direct copy-paste or upload into [STRING-db](https://string-db.org) for PPI network reconstruction. |
| **Strict OOP Architecture** | Single Responsibility Principle throughout: distinct classes for loading (`GeneSetLoader`), set algebra (`GeneSetIntersector`), rendering (`VennDiagramRenderer`), and export (`HubGeneExporter`). |
| **Defensive Programming** | Every I/O boundary is wrapped in explicit, descriptive exception handling — malformed CSVs, missing columns, empty datasets, and empty intersections all fail gracefully with actionable error messages. |
| **Fully Documented & Type-Hinted** | Google-style docstrings and complete type annotations across every class and method, suitable for Sphinx-based documentation generation. |
| **Configurable via CLI** | Every parameter — input paths, gene column, legend labels, output format, DPI, case sensitivity — is exposed through `argparse`, with sensible scientific defaults. |

---

## Directory Structure

```
network-pharmacology-step3/
│
├── step3_gene_intersection.py        # Main OOP pipeline script
│
├── data/
│   ├── MAP_targets.csv               # Drug A — gene targets (e.g., MAP)
│   ├── Adenosine_targets.csv         # Drug B — gene targets (e.g., PDRN)
│   └── HDF_aging_targets.csv         # Disease/context — target gene set
│
└── results/                          # Auto-generated on execution
    ├── Figure_VennDiagram_HubGenes.tiff
    └── Hub_Genes_for_STRING.csv
```

> **Note:** The `results/` directory is created automatically by the pipeline if it does not already exist — no manual setup is required.

---

## Installation

### Prerequisites

- **Python ≥ 3.9**
- `pip` package manager

### Dependencies

Install the required scientific computing and visualization libraries:

```bash
pip install pandas matplotlib matplotlib-venn
```

| Package | Purpose |
|---|---|
| `pandas` | CSV parsing, data cleaning, and tabular manipulation |
| `matplotlib` | Figure rendering and high-resolution export engine |
| `matplotlib-venn` | Proportional 3-set Venn diagram construction |

---

## Usage (CLI Example)

The tool is invoked from the command line and supports full configuration of input sources, gene column targeting, legend labeling, and output resolution.

### Real-World Example — MAP & PDRN Synergy in Human Dermal Fibroblasts

```bash
python step3_gene_intersection.py \
    --drug-a data/MAP_targets.csv \
    --drug-b data/Adenosine_targets.csv \
    --disease data/HDF_aging_targets.csv \
    --gene-column "Gene_Symbol" \
    --drug-a-label "MAP Targets" \
    --drug-b-label "Adenosine (PDRN) Targets" \
    --disease-label "Skin Fibroblast / Aging Targets" \
    --output-dir results/ \
    --figure-format tiff \
    --dpi 300
```

### Argument Reference

| Argument | Default | Description |
|---|---|---|
| `--drug-a` | `data/MAP_targets.csv` | CSV path for Drug A target gene symbols |
| `--drug-b` | `data/Adenosine_targets.csv` | CSV path for Drug B target gene symbols |
| `--disease` | `data/HDF_aging_targets.csv` | CSV path for disease/context target gene symbols |
| `--gene-column` | first column | Column name containing gene symbols |
| `--drug-a-label` | `"MAP Targets"` | Legend label for Drug A in the Venn diagram |
| `--drug-b-label` | `"Adenosine (PDRN) Targets"` | Legend label for Drug B in the Venn diagram |
| `--disease-label` | `"Skin Fibroblast / Aging Targets"` | Legend label for the disease/context set |
| `--output-dir` | `results/` | Destination directory for all output artifacts |
| `--figure-format` | `tiff` | Output image format: `tiff` or `png` |
| `--dpi` | `300` | Resolution of the exported figure |
| `--case-sensitive` | `False` (flag) | Preserve gene symbol case during matching |

> Running the script with **no arguments** falls back to the defaults above, allowing rapid execution for the canonical MAP–PDRN–HDF aging use case.

---

## Outputs

Upon successful execution, the pipeline populates the `results/` directory (or a custom path via `--output-dir`) with two artifacts:

### 1. `Figure_VennDiagram_HubGenes.tiff`
A proportional, 3-set Venn diagram rendered at **300 DPI**, with region cardinalities and configurable legend labels for Drug A, Drug B, and the disease/context set. This resolution satisfies the minimum figure quality threshold required by most Q1 journals (e.g., Elsevier, Springer Nature, Wiley).

### 2. `Hub_Genes_for_STRING.csv`
A single-column, **index-free** CSV file containing only the genes surviving the strict A ∩ B ∩ C intersection, under the header `Gene_Symbol`. This file can be directly pasted into the STRING-db multi-protein search interface for immediate PPI network construction.

```
Gene_Symbol
COL1A1
CCN1
CCN2
ADORA2A
...
```

---

## Troubleshooting

### `UnicodeDecodeError: 'utf-8' codec can't decode byte ...`

**Cause:** This error occurs when an input CSV was saved by Microsoft Excel using a regional **ANSI/Windows-1252** encoding rather than UTF-8 — a frequent occurrence when exporting from SwissTargetPrediction or Enrichr results and re-saving locally on Windows.

**Resolution:**

1. Open the offending CSV file in a plain-text editor such as **Notepad** (Windows) or **TextEdit** (in plain-text mode, macOS).
2. Select **File → Save As**.
3. In the encoding dropdown, choose **UTF-8** (not "UTF-8 with BOM" if avoidable).
4. Save and re-run the pipeline.

Alternatively, on Windows, Excel's **"CSV UTF-8 (Comma delimited) (*.csv)"** export option (available in newer Excel versions) bypasses this issue entirely at the point of export.

---

## About the Author

**Mohammad Esfandiyari, Pharm.D. candidate**
Final-Year Pharm.D. Candidate
Department of Biochemistry, Faculty of Pharmacy
Tehran Medical Sciences, Islamic Azad University — Tehran, Iran

Dr. Esfandiyari specializes in **human skin fibroblast biology**, **cellular microenvironment engineering**, **anti-aging pharmacology**, and **advanced computational network pharmacology modeling**. His research integrates wet-lab molecular techniques (MTT viability assays, RT-PCR quantification of ECM and proliferation markers) with systems-level bioinformatics — including target prediction, protein–protein interaction network reconstruction, and pathway enrichment — to elucidate the mechanistic basis of synergistic dermatological therapeutics.

This tool was developed as part of his ongoing thesis investigating the synergistic effects of **Magnesium Ascorbyl Phosphate (MAP)** and **Adenosine/PDRN** on human dermal fibroblast biology, with particular emphasis on extracellular matrix remodeling.

---

## How to Cite

If this pipeline, in whole or in part, contributes to your research workflow, results, or publication, please cite this repository to provide proper academic attribution.

### APA Format

> Esfandiyari, M. (2026). *Network Pharmacology Hub Gene Intersection Engine: An Object-Oriented Pipeline for Synergistic Target Discovery* (Version 1.0) [Computer software]. GitHub. https://github.com/yourusername/network-pharmacology-step3

### BibTeX

```bibtex
@software{Esfandiyari_NetPharm_HubGene_2026,
  author       = {Esfandiyari, Mohammad},
  title        = {{Network Pharmacology Hub Gene Intersection Engine: An Object-Oriented Pipeline for Synergistic Target Discovery}},
  year         = {2026},
  publisher    = {GitHub},
  version      = {1.0},
  url          = {https://github.com/yourusername/network-pharmacology-step3},
  note         = {Step 3 of a multi-stage Network Pharmacology bioinformatics pipeline}
}
```

> **Please replace the placeholder GitHub URL above with your actual repository address prior to publication.** A DOI may also be minted via [Zenodo](https://zenodo.org/) by linking your GitHub repository, which will generate a permanent, citable archival record for inclusion in manuscript Methods or Data Availability sections.

---

<p align="center">
  <sub>Built with rigor for the Network Pharmacology research community. Contributions, issues, and forks are welcome.</sub>
</p>
