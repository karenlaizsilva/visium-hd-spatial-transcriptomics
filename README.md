# Spatial Transcriptomics High-Dimensional Clustering Pipeline: Unsupervised Machine Learning, Big Data ETL & Statistical Genomics

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Scanpy](https://img.shields.io/badge/Scanpy-Single--Cell%20Analysis-brightgreen.svg)](https://scanpy.readthedocs.io/)
[![SpatialData](https://img.shields.io/badge/SpatialData-Multimodal%20Omics-orange.svg)](https://spatialdata.scverse.org/)
[![Harmony](https://img.shields.io/badge/Integration-Harmony%20Algorithm-purple.svg)](https://github.com/slowkow/harmonypy)
[![MBA-USP](https://img.shields.io/badge/USP%2FESALQ-MBA%20Data%20Science%20%26%20Analytics-red.svg)](https://mbaesalq.usp.br/)

An end-to-end Big Data & Machine Learning analytics pipeline designed to ingest, process, integrate, cluster, and statistically validate massive-scale spatial transcriptomics matrices (**Visium HD at sub-cellular 2 µm resolution**). 

Developed as the Capstone Project for the **MBA in Data Science and Analytics at the University of São Paulo (USP/ESALQ)**, this project demonstrates scalable data engineering and unsupervised graph-based clustering applied to complex biological spaces, benchmarking against peer-reviewed clinical cohorts (Nature Genetics CRC dataset) and isolating pathological anomalies in clinical case studies.

---

## 📌 Executive Summary & Analytical Highlights

* **Scalable Big Data Architecture:** Ingested and orchestrated over **100 GB of multi-lane raw sequencing files (FASTQ, high-res H&E microscopy TIFFs, CytAssist spatial coordinates)** using Python CLI automation (`txg CLI`) and custom cloud ETL scripts.
* **Multimodal Spatial Data Modeling:** Designed an ETL workflow consolidating individual outputs into unified **`SpatialData`** objects across 3 interoperable layers:
  1. High-resolution raster images (RGB);
  2. Vectorized geometric spatial grids (`GeoDataFrame` polygons);
  3. Expression count matrices (`AnnData` with hundreds of thousands of observations $\times$ 18,000+ genes).
* **High-Dimensional Latent Space Reduction:** Addressed extreme sparsity and variance stabilization via `log1p` transformation, Highly Variable Gene (HVG) selection (top 2,000 to 10,000 features), and Large-Scale Sparse Eigenvalue Decomposition (**PCA via ARPACK solver**, extracting 50 principal components with visual elbow validation).
* **Batch Effect Correction & Multi-Sample Integration:** Mitigated heavy technical platform noise across distinct patient samples using the **Harmony matrix integration algorithm** projected onto the PCA latent space.
* **Graph-Based Community Detection (Unsupervised Clustering):** Built K-Nearest Neighbors (**KNN graphs with Pearson correlation metrics**) and calibrated the **Leiden community detection algorithm**, systematically benchmarking hyperparameters (k-connectivity 30–50; resolution 0.5–4.0) to optimize network modularity.
* **Rigorous Non-Parametric Statistical Testing:** Identified differential molecular signatures and validated cluster identities using **Wilcoxon rank-sum tests**, **Log2 Fold Change (L2FC)**, **Benjamini-Hochberg FDR adjustments ($Padj < 0.05$)**, **Hypergeometric enrichment tests**, **Spearman rank correlation ($\rho = 0.66$)**, and Chi-Square distribution assessments against published literature.

---

## 🏗️ Analytics Workflow & Pipeline Architecture

```
[Raw FASTQ & Multi-Gigabyte Microscopy] 
               │
               ▼
   [Local Python ETL & Cloud Ingestion]
               │  (Integrity checks, Zarr conversion)
               ▼
  [Unified SpatialData Object (AnnData + GeoDataFrame + Image)]
               │
               ▼
 [Data Quality Control & Outlier Filtering]
               │  (Bivariate QC: UMI distribution, mitochondrial % < 20%, 5th/95th percentiles)
               ▼
[Variance Stabilization & Dimensionality Reduction]
               │  (normalize_total, log1p, HVG selection, ARPACK PCA)
               ▼
[Geometric Sketching & Latent Batch Integration]
               │  (Geosketch sub-sampling + Harmony multi-patient alignment)
               ▼
    [Graph Construction & Community Detection]
               │  (KNN Graph with Pearson Distance + Leiden Algorithm Tuning)
               ▼
[Multidimensional Projection & Statistical Differential Testing]
               │  (UMAP visualization, Wilcoxon rank-sum, L2FC, Benjamini-Hochberg FDR)
               ▼
[Morphological Tissue Overlay & Clinical Validation]
```

---

## 🔬 Methodological Validation & Clinical Case Study

### 1. Benchmark & Quality Control Validation (Nature Genetics CRC Cohort)
To ensure algorithmic rigor and reproducibility prior to patient deployment, the entire pipeline was benchmarked against the public Visium HD colorectal cancer (CRC) dataset validated by *Oliveira et al. (Nature Genetics, 2025)*:
* **Structural Integrity:** Consolidated **652,256 spatial observations (bins) across 4 patient samples** into a single unified coordinate system across 18,085 shared genes.
* **Iterative Hyperparameter Optimization (6 Experimental Setups):**
  * Evaluated iterations from 100k subsets to full-scale datasets. Only the full-scale matrix integrated with Harmony and calibrated Leiden resolution ($1.5$) successfully captured continuous biological gradients (73 sub-communities).
* **Statistical Convergence:**
  * **Hypergeometric Testing:** Identified Goblet cell cluster markers matching literature with extreme statistical significance ($p = 6.57 \times 10^{-6}$ and $1.67 \times 10^{-6}$).
  * **Cell-Type Mapping:** Macrophage markers ($p = 2.07 \times 10^{-7}$) and epithelial lineages ($p = 6.56 \times 10^{-9}$) aligned with clinical ground truth.
  * **Abundance Preservation:** Replicated tissue proportions with high consistency, achieving a **Spearman rank correlation of 0.66** against published single-cell atlases.

### 2. Clinical Case Study: Testicular Microenvironment & Cellular Immaturity
The validated architecture was applied to an ultra-high resolution ($2\ \mu\text{m}$ bins) comparative dataset comprising a Control Patient (PC) and a Patient with a genetic mutation in the *MYRF* gene associated with Sertoli Cell-Only Syndrome (PM):
* **Data-Guided Adaptive QC:** Filtered extreme tails (5th and 95th percentiles), yielding exceptional data retention ($97.57\%$ for PM and $88.52\%$ for PC).
* **Unsupervised Discovery:** The Leiden algorithm partitioned the tissue into $>30$ discrete functional microdomains, successfully separating support tissues from germ cell lineages without supervisory bias.
* **Mathematical Isolation of Pathology:**
  * Differential expression analysis (Wilcoxon rank-sum with Benjamini-Hochberg correction) revealed severe transcriptomic deviation: support cell clusters (Leydig and Sertoli) in the pathological sample exhibited massive hyperplasia ($>30\times$ cell count increase) and positive L2FC for mitochondrial stress and fibrosis markers.
  * In contrast, germline clusters demonstrated extreme negative L2FC, quantitatively proving complete maturation arrest and juvenile cellular immaturity.

---

## 💻 Tech Stack & Analytical Libraries

| Domain | Tools & Libraries | Key Application in Pipeline |
| :--- | :--- | :--- |
| **Language & Environment** | `Python 3.10+`, `Google Colaboratory` | Scripted reproducible data science environment |
| **Omics & Single-Cell** | `Scanpy`, `AnnData` | Count matrix manipulation, normalization, HVG, PCA, KNN |
| **Spatial Data Engineering** | `SpatialData`, `Zarr`, `GeoPandas`, `Shapely` | Out-of-core multidimensional storage, bounding box cropping (`crop0`), coordinate transforms |
| **Machine Learning** | `Leidenalg`, `Harmony (harmonypy)`, `Geosketch` | Graph community detection, batch effect correction, geometric subsampling |
| **Dimensionality Reduction** | `PCA (ARPACK solver)`, `UMAP` | Sparse matrix decomposition, 2D manifold projection |
| **Statistical Analysis** | `SciPy (scipy.stats)`, `Statsmodels` | Wilcoxon rank-sum, Hypergeometric test, Spearman correlation, Chi-Square, Benjamini-Hochberg |
| **Data Processing & Viz** | `NumPy`, `Pandas`, `Matplotlib`, `Seaborn` | Vectorized wrangling, violin plots, spatial histology overlays |

---

## 📂 Repository Structure

```
├── notebooks/
│   ├── 01_extracao_e_processamento_dados.ipynb   # Cloud ingestion (txg CLI), FASTQ ETL & Zarr packaging
│   ├── 02_benchmarking_e_validacao_crc.ipynb      # Methodological validation on 650k+ bins CRC reference cohort
│   └── 03_estudo_de_caso_espermatogenese.ipynb    # Case study: 2 µm resolution clustering, differential testing & tissue mapping
├── README.md                                      # Project documentation & technical summary
```

---

## 🚀 How to Run & Reproduce

1. **Clone the repository:**
   ```bash
   git clone https://github.com/karenlaizsilva/visium-hd-spatial-transcriptomics.git
   cd visium-hd-spatial-transcriptomics
   ```

2. **Environment Setup:**
   Install required dependencies via `pip`:
   ```bash
   pip install scanpy spatialdata geopandas shapely harmonypy geosketch scipy statsmodels
   ```

3. **Execution Sequence:**
   * Run `01_extracao_e_processamento_dados.ipynb` to inspect the ETL architecture and data schemas.
   * Run `02_benchmarking_e_validacao_crc.ipynb` to review benchmark experiments, quality control filtering, and hyperparameter tuning.
   * Run `03_estudo_de_caso_espermatogenese.ipynb` to explore the unsupervised Leiden clustering and differential expression statistical tests.

---

## 👤 Author & Academic Context

* **Author:** **Karen Laiz da Silva**
  * *B.Sc. in Chemical Engineering* (UFSCar)
  * *MBA in Data Science and Analytics* (USP/ESALQ)
  * [LinkedIn](https://www.linkedin.com/in/karenlaizsilva) | [GitHub](https://github.com/karenlaizsilva)
* **Advisor:** Prof. Dr. Gian Carlo Decarli (USP/ESALQ)
* **Academic Context:** Developed as the Capstone Project for the MBA in Data Science and Analytics, University of São Paulo (USP/ESALQ). Code and analytical architecture are publicly available for reproducibility, while proprietary/unpublished clinical case study data are restricted.
