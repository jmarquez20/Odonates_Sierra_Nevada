Contrasting Metacommunity Assembly, Functional Redundancy, and Cross-Habitat Stepping-Stone Connectivity of Odonate Assemblages Across a Mediterranean Mountain Massif

This repository contains the custom R scripts and processed community, environmental, functional trait, and spatial datasets required to reproduce the analyses and figures presented in the manuscript:

Márquez, F. J., Romero Martín, Á., & López Montoya, A. J. Contrasting Metacommunity Assembly, Functional Redundancy, and Cross-Habitat Stepping-Stone Connectivity of Odonate Assemblages Across a Mediterranean Mountain Massif. Submitted to Diversity (Special Issue: Aquatic Biodiversity and Habitat Restoration—Second Edition).

1. What the Project Does

This project implements a multi-dimensional ecological and statistical workflow to dissect how taxonomic, functional, and spatial metacommunity dynamics interact across running (lotic) and standing (lentic) freshwaters in the Sierra Nevada National and Natural Park (southeastern Iberian Peninsula; 240–3,060 m a.s.l.).

Using a dataset of 13,599 odonate larvae across 30 species sampled at 205 positive stations (out of 244 surveyed localities across five hydrological catchments: Genil, Guadalfeo, Fardes, Adra, and Andarax), the R pipeline executes:

•	Coverage-Standardized Diversity (iNEXT, vegan): Alpha and regional (γ Hill numbers (0D, 1D, 2D) and incidence-based completeness (Chao2).

•	Beta & Zeta Diversity Partitioning (betapart, adespatial, zetadiv): Additive partitioning into spatial turnover (βSIM) and nestedness (βSNE), Local and Species Contributions to Beta Diversity (LCBD/SCBD), multi-site zeta decay (ζ1– ζ6), and null models (Raup-Crick, NODF, C-score).

•	Joint Species Distribution Modeling & Dark Diversity (gllvm, DarkDiv): Separation of abiotic responses from residual interspecific co-occurrence and estimation of site-specific probabilistic species pools and community completeness.

•	Trait-Based Functional Diversity & Redundancy (mFD): Projection of four larval/adult traits (microhabitat guild, voltinism, thermal affinity, adult dispersal) into PCoA space to quantify functional Hill numbers (FDq=0,1,2), FRic, FEve, FDis, functional redundancy (1 - FDq=0}/S), and null-model standardized effect sizes (SES).

•	Cross-Habitat Stepping-Stone Connectivity (igraph, vegan): Bipartite cross-system networks, multinomial specialist/generalist classification (CLAM), topographic cost-distance graphs, betweenness centrality, and distance-based Moran's eigenvector maps (dbMEM) variation partitioning.

•	Zero-Inclusive, Detection & Fourth-Corner Models (glmmTMB, unmarked): Hurdle models across all 244 surveyed stations, thermal offset linear mixed models, stacked multi-species occupancy-detection models, trait-environment fourth-corner GLMMs, and temporal turnover partitioning.


2. Why This Project Is Useful
•	Reproducibility & Transparency: Provides an end-to-end, fully reproducible analytical template for freshwater community ecologists working across steep elevational and hydrological gradients.

•	Multi-Faceted Biodiversity Integration: Bridges taxonomic, functional, probabilistic dark diversity, and spatial graph-theory approaches within a single R workflow—moving beyond simple species richness to evaluate ecosystem resilience and ecological insurance.

•	Evidence-Based Conservation & Restoration: Quantifies the complementary roles of perennial mountain streams (Class I), natural alpine ponds/borreguiles (Class II), and artificial agricultural reservoirs/balsas (Class III), offering concrete metrics to guide wetland conservation and ecological retrofitting in aridifying Mediterranean mountains.


4. Getting Started
Prerequisites
Ensure you have R ($\ge 4.4.0$) (tested on R v. 4.6.0) and RStudio installed. Install the required CRAN packages by running:
install.packages(c( "dplyr", "tidyr", "ggplot2", "vegan", "iNEXT", "betapart", "adespatial", "zetadiv", "gllvm", "DarkDiv", "mFD", "igraph", "glmmTMB", "unmarked", "DHARMa", "spdep"))

Repository Structure


Odonates_Sierra_Nevada/

├── data/

│   ├── community_matrix.csv      # Station-level pooled larval abundances (205 stations × 30 species)

│   ├── survey_visits_244.csv     # Visit-level records across all 244 surveyed Class I–III stations

│   ├── env_descriptors.csv       # Topographic, physicochemical, and habitat quality variables

│   └── species_traits.csv        # Functional life-history and ecological trait matrix (30 species)

├── scripts/

│   └── main_analysis_pipeline.R  # Complete reproducible R script for all models, tables, and figures

├── figures/                      # Output directory for generated high-resolution plots

└── README.md


Running the Analyses

1.	Clone or download this repository to your local machine:
2.	git clone https://github.com/jmarquez20/Odonates_Sierra_Nevada.git
3.	Open RStudio and set the working directory to the root folder of the repository (or open the .Rproj file).
4.	Execute scripts/main_analysis_pipeline.R sequentially to reproduce the statistical outputs, summary tables, and figures.
5. Where to Get Help
•	Issues & Bug Reports: If you encounter any problems running the scripts or have questions about data formatting, please open an issue in the GitHub Issues tab.
•	Scientific & Methodological Inquiries: For questions regarding field sampling protocols, taxonomic identification, or ecological interpretation, please contact the corresponding author directly via email.
•	Raw Survey Database: The complete visit-by-visit raw survey dataset is available from the authors upon reasonable request.

4. Maintainers and Contributors

•	Prof. Dr. Francisco J. Márquez (Maintainer & Corresponding Author) — Conceptualization, software development, formal statistical/ecological analysis, and manuscript writing. 
Departamento de Biología Animal, Biología Vegetal y Ecología, Universidad de Jaén (Spain).
Email: jmarquez@ujaen.es | ORCID: 0000-0002-1450-6235

•	Ángel Romero Martín — Field sampling design, larval collection, environmental characterization, and taxonomic identification.
Parque Nacional y Parque Natural de Sierra Nevada, Consejería de Sostenibilidad y Medio Ambiente – Junta de Andalucía (Spain).
ORCID: 0009-0002-6366-1925

•	Dr. Antonio Jesús López Montoya — R script development, statistical modeling, and manuscript review/editing.
Department of Statistics and Operational Research, University of Granada (Spain).
ORCID: 0000-0002-0453-7978


Acknowledgments & Permits

Field surveys were conducted with the authorization and logistical support of the management staff of the Sierra Nevada National and Natural Park (Consejería de Sostenibilidad y Medio Ambiente, Junta de Andalucía)






