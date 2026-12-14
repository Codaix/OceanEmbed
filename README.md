# 🌊 Ocean Embed: Ocean Subsurface Temperature Reconstruction

### Reconstructing subsurface ocean temperatures using satellite observations, Argo profiling floats, and physics-informed machine learning.

---

## 📌 Project Overview

Ocean Embed is a research-oriented project focused on reconstructing ocean temperatures below the surface using observable oceanographic and satellite-derived information.

Satellites provide extensive information about surface ocean conditions, whereas measurements at deeper levels are comparatively sparse. This project explores how surface observations can be combined with actual subsurface measurements to develop a reliable temperature reconstruction framework.

The long-term objective is to build a spatial-temporal deep learning system that estimates ocean temperature profiles from the surface down to 2000 metres, while accounting for physical consistency and prediction uncertainty.

The project is being developed in two phases. Phase 1 establishes the data foundation and validates the preprocessing pipeline. Phase 2 will extend this foundation towards machine learning, deep learning, and large-scale reconstruction experiments.

## 🎯 Project Objectives

- Establish a reliable oceanographic dataset using quality-controlled Argo observations.
- Integrate satellite-derived sea surface temperature with subsurface measurements.
- Develop a reproducible preprocessing pipeline for oceanographic data.
- Investigate spatial and temporal relationships between surface conditions and subsurface temperature.
- Develop and compare machine learning and deep learning reconstruction approaches.
- Evaluate model reliability across different depths and ocean basins.
- Incorporate physical constraints and uncertainty estimation into future modelling experiments.

## 📊 Phase 1: Data Feasibility and Preprocessing

The initial implementation focuses on the Northern Indian Ocean using real oceanographic observations.

**Study Area:** Northern Indian Ocean  
**Geographical Coverage:** 60°E–80°E, 5°N–20°N  
**Observation Period:** January 2019

### Dataset Sources

| Dataset | Purpose |
|---|---|
| Argo Profiling Floats | Subsurface temperature observations and reference profiles |
| NOAA OISST v2.1 | Satellite-derived and in-situ blended sea surface temperature |

### Data Processing Results

The Phase 1 pipeline retrieved and processed oceanographic observations with the following results:

| Parameter | Result |
|---|---:|
| Raw Argo profiles | 211 |
| Initial floats represented | 69 |
| Profiles retained after QC | 197 |
| Floats retained after QC | 64 |
| Valid temperature measurements | 49,293 |
| SST spatial resolution | 0.25° |
| SST grid dimensions | 60 × 80 |

### Implemented Processing Steps

1. **Data Acquisition:** Retrieved Argo profiling float observations and NOAA OISST data from their respective data services.

2. **Quality Control:** Applied oceanographic quality-control filtering to identify and exclude invalid observations while preserving the original source data.

3. **Depth Conversion:** Converted pressure measurements into depth coordinates using the TEOS-10 oceanographic framework.

4. **Profile Construction:** Organized validated temperature measurements into structured oceanographic profiles for subsequent analysis.

5. **Data Validation:** Generated summary statistics and checked the consistency and reproducibility of the processed observations.

6. **Visualization and Reporting:** Produced diagnostic tables, figures, and metadata to document the feasibility pipeline.

## 🧠 Phase 2: Planned Machine Learning and Deep Learning Development

The next development phase will extend the regional feasibility pipeline into a larger reconstruction framework.

The proposed modelling workflow includes:

- **Baseline Models:** Establish climatology and traditional machine learning benchmarks.
- **Spatial-Temporal Learning:** Investigate CNN and ConvLSTM architectures to capture relationships across geographical locations and time.
- **Vertical Temperature Reconstruction:** Develop a decoder capable of estimating temperature profiles at multiple ocean depths.
- **Physics-Informed Learning:** Experiment with physically justified constraints to improve the consistency of predicted ocean conditions.
- **Uncertainty Estimation:** Investigate probabilistic prediction methods to quantify the reliability of reconstructed temperature profiles.
- **Model Evaluation:** Compare reconstruction performance using independent observations, depth-based metrics, and basin-level validation.

*Note: These are planned development activities and are not presented as completed model results.*

## 🏗️ System Architecture

The proposed system follows a modular data-to-model workflow:

```text
       Oceanographic Data Sources
                  |
          +-------+-------+
          |               |
       Argo Data       NOAA OISST
          |               |
          v               v
      Data Retrieval and Validation
                  |
                  v
          Quality Control
                  |
                  v
       TEOS-10 Depth Conversion
                  |
                  v
       Profile Construction
                  |
                  v
       Dataset Preparation
                  |
                  v
       Machine Learning Models
                  |
                  v
       Spatial-Temporal Learning
                  |
                  v
     Subsurface Temperature Estimates
                  |
                  v
       Evaluation and Uncertainty
```

The data acquisition, quality-control, profile construction, and reporting stages are implemented in Phase 1. The modelling and evaluation stages belong to Phase 2.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3 |
| Data Processing | Pandas, NumPy |
| Oceanographic Data | Argo, NOAA OISST |
| Data Retrieval | argopy, ERDDAP, THREDDS |
| Oceanographic Calculations | TEOS-10 / GSW |
| Scientific Data Formats | NetCDF |
| Visualization | Matplotlib |
| Planned Deep Learning | PyTorch |
| Planned Spatial Processing | Xarray, Cartopy, xESMF |

## 📂 Repository Structure

The Phase 1 implementation follows a modular, file-based architecture.

```text
Ocean-Subsurface-Feasibility/
│
├── data/
│   ├── raw/
│   │   ├── argo/
│   │   └── oisst/
│   │
│   ├── processed/
│   └── metadata/
│
├── outputs/
│   ├── figures/
│   ├── figures_300dpi/
│   ├── tables/
│   └── metrics/
│
├── report_figures/
│
├── src/
│   ├── fetch_argo.py
│   ├── fetch_oisst.py
│   ├── qc_argo.py
│   ├── build_profiles.py
│   ├── make_tables.py
│   ├── make_figures.py
│   ├── plot_oisst_argo.py
│   ├── export_figures_300dpi.py
│   ├── write_summary.py
│   └── common.py
│
├── README.md
├── NOTES.md
├── QC_RULES.md
└── requirements.txt
```

## 🔬 Research and Evaluation Strategy

The project emphasizes reliable scientific evaluation rather than relying solely on model accuracy.

The planned evaluation framework includes:

- Separating training, validation, and testing observations before fitting preprocessing transformations.
- Preventing data leakage between profiling floats, geographical regions, and observation periods.
- Measuring reconstruction errors at actual observed Argo depths.
- Reporting performance separately across different ocean depth ranges and basins.
- Comparing predictions against independent observations.
- Evaluating uncertainty calibration alongside conventional prediction accuracy.
- Testing physical constraints individually to understand their contribution.

## 📈 Current Development Status

| Component | Status |
|---|---|
| Literature Review | Completed |
| Argo Data Acquisition | Completed |
| NOAA OISST Retrieval | Feasibility retrieval completed |
| Argo Quality Control | Completed |
| TEOS-10 Depth Conversion | Completed |
| Temperature Profile Construction | Completed |
| Diagnostic Tables and Figures | Completed |
| Multi-source Data Alignment | Planned |
| Leakage-safe Dataset Splitting | Planned |
| Machine Learning Baselines | Planned |
| ConvLSTM Development | Planned |
| Physics-informed Modelling | Planned |
| Uncertainty Estimation | Planned |
| Multi-basin Evaluation | Planned |

## ⚠️ Current Scope and Limitations

The completed feasibility study covers one region and one observation month. It does not yet represent a global reconstruction system.

Current limitations include:

- Limited geographical and temporal coverage.
- Surface temperature is the only satellite-derived input used in the completed feasibility pipeline.
- Additional surface variables, including satellite altimetry, wind, and bathymetry, still require integration.
- Deep learning models have not yet been trained or benchmarked.
- Global generalization and uncertainty calibration remain future research objectives.

## 🚀 Future Development

The planned development roadmap includes:

1. Expanding data collection across multiple ocean basins and observation periods.
2. Integrating satellite altimetry, ERA5 wind fields, and bathymetric information.
3. Building a leakage-aware dataset with spatial and temporal alignment.
4. Training baseline machine learning and ConvLSTM models.
5. Developing a vertical temperature reconstruction architecture.
6. Incorporating scientifically justified physical constraints.
7. Implementing uncertainty-aware prediction and evaluation.
8. Comparing results across different depths and geographical regions.

## 📚 References and Data Sources

- **Argo Global Data Assembly Centres:** https://argo.ucsd.edu/data/data-from-gdacs/
- **NOAA Optimum Interpolation SST:** https://www.ncei.noaa.gov/products/optimum-interpolation-sst
- **TEOS-10 Oceanographic Framework:** https://www.teos-10.org/
- **argopy Documentation:** https://argopy.readthedocs.io/
- **Copernicus Marine Data Store:** https://data.marine.copernicus.eu/
- **ERA5 Reanalysis:** https://cds.climate.copernicus.eu/

## 👨‍💻 Project Repository

**GitHub:** https://github.com/biplavbarua/Ocean-Subsurface-Feasibility

---

### Project Summary

Ocean Embed explores the intersection of oceanography, scientific data engineering, and machine learning. By establishing a reproducible foundation from real ocean observations, the project aims to advance reliable subsurface temperature reconstruction and improve our understanding of ocean conditions beyond the surface.

**Project Focus:** Oceanographic Data Processing | Scientific Machine Learning | Spatial-Temporal Modelling | Physics-Informed AI
