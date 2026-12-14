# Intratumoral Microbiota & Host RNA Alternative Splicing in Colorectal Cancer (CRC)

Computational investigation of the interplay between intratumoral microbial signatures and host alternative RNA splicing across Colorectal Cancer cohorts[span_4](start_span)[span_4](end_span).

## Current Stage

* Phase 0 (Done): GitHub organization (`GlobalBio-Insilico`), repository setup, and literature review matrix template (`Matriz_Revisao_Literatura_Microbiota_Splicing_CCR.xlsx`)[span_5](start_span)[span_5](end_span).
* Phase 1 (In Progress): Populating the literature matrix across our four pillars and mapping European CRC RNA-seq cohorts[span_6](start_span)[span_6](end_span).
* Phase 2 (Next): RNA-seq preprocessing, microbial deconvolution, alternative splicing quantification, and statistical analysis[span_7](start_span)[span_7](end_span).

## Team & Responsibilities

* Jawad Ahmad: Pillar 1 literature (intratumoral microbiota in CRC), shared Pillar 3 mechanistic bridge, and host alternative splicing quantification[span_8](start_span)[span_8](end_span).
* Luan: Pillar 2 literature (host alternative splicing & splicing factors in CRC), shared Pillar 3 mechanistic bridge, RNA-seq analysis, and functional enrichment[span_9](start_span)[span_9](end_span).
* Ingrid: Repository setup & `README.md`, Pillar 4 literature (European CRC RNA-seq cohorts & deconvolution methods), and integrative statistical analysis[span_10](start_span)[span_10](end_span).

## Literature Review Workflow

To prevent Excel conflicts on GitHub, do not overwrite the base template directly. Download `Matriz_Revisao_Literatura_Microbiota_Splicing_CCR.xlsx`, fill in your entries, and upload your copy with your name (e.g. `Matriz_Luan.xlsx`) or via a separate branch before we merge everything into a master file[span_11](start_span)[span_11](end_span).

## Literature Review Synthesis

The literature review consolidated a body of 26 unique scientific studies strategically distributed across four thematic pillars: characterization of the intratumoral microbiota in colorectal cancer (CRC), profiling of host alternative splicing (AS), mechanistic intersections between the microbiota and post-transcriptional regulation, and bioinformatic tools for cellular deconvolution and low-biomass decontamination.

The primary finding of this bibliographic analysis is the confirmation of a critical gap in the literature: to date, no studies in CRC patient cohorts simultaneously integrate intratumoral microbiota profiling and the quantification of alternative splicing events within the same tumor microenvironment. Currently, the connection between these two phenomena relies on three lines of indirect evidence: the uncoupling of adherent microbiota, transcriptome, and splicing observed in the inflamed mucosa of patients with inflammatory bowel disease (Häsler et al., 2016; Matos & Jordan, 2025); in vitro evidence showing that butyrate, a bacterial metabolite derived from dietary fiber fermentation, remodels the alternative splicing of 1,589 genes in CRC cells via histone hyperacetylation and RNA Polymerase II acceleration (Ali et al., 2021); and the recurrent convergence of both axes onto the same host signaling cascades, notably NF-κB, Wnt/β-catenin, and PI3K-Akt.

Within the intratumoral microbiota axis, large-scale cohorts—most notably the Swedish U-CAN study (Shi et al., 2025; n = 937) and integrative TCGA analyses (Roelands et al., 2023; Wang et al., 2025; Liu et al., 2023)—demonstrate that signatures enriched in Fusobacterium nucleatum, Bacteroides fragilis, and pks+ Escherichia coli are associated with hypoxia (HIF1A), chronic inflammation, immunosuppression, and poorer overall survival. Conversely, profiles with higher abundance of Ruminococcus bromii and short-chain fatty acid-producing bacteria correlate with enhanced antitumor immune infiltration and improved prognosis. However, computational studies warn that associations observed in bulk RNA-seq data can be heavily confounded by variations in the proportion of tumor-infiltrating immune and stromal cells, requiring rigorous cellular deconvolution strategies.

Within the host alternative splicing axis, large-scale analyses (Xiong et al., 2018; Marx et al., 2024) establish that exon skipping (SE) is the predominant splicing event in CRC and holds independent prognostic value, as observed in the CXCL12-AT and CSTF3-RI isoforms. Recent functional studies further elucidate the underlying molecular mechanisms, demonstrating that splicing factors such as SF3B3, DDX21, and GEMIN5 drive oncogenic isoforms (STOX1-L and ARHGEF11) that promote invasion, apoptosis resistance, and proteostasis imbalance (Zhou et al., 2026; Lv et al., 2026; Wang et al., 2026). Of particular relevance to the project's metabolic hypothesis, post-translational modification via 2-hydroxyisobutyrylation has been shown to stabilize the splicing factor SRSF9 to promote liver metastasis through the CD44v8-10 isoform (Zhang et al., 2026), suggesting a plausible pathway through which microbial metabolites may modulate the host splicing machinery.

Finally, the methodological literature defines the bioinformatic architecture required to mitigate technical biases in the field, particularly low-biomass noise and tumor heterogeneity. For microbial detection from human sequencing data, the use of taxonomic classifiers such as Kraken2 combined with modern computational decontamination frameworks like PRISM (Ghaddar et al., 2026) stands out. To control for the confounding effect of tumor microenvironment cellular composition, single-cell reference-based deconvolution methods such as BayesPrism and SQUID (Li et al., 2026; Avila Cobos et al., 2023) prove superior for estimating cell fractions in bulk RNA-seq. The analytical workflow is completed with alignment via STAR, differential splicing quantification using the rMATS hierarchical model with unpooled biological replicates (Shen et al., 2014), and integrated functional enrichment via clusterProfiler 4.0 (Wu et al., 2021).
