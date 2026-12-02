# Cross-Environment ARG Flow in PET-Enrichment MAGs

## Project Description

This project investigates whether the origin environment of microbial communities (seawater, landfill soil, or cow dung) influences the antimicrobial resistance (ARG) profile of bacteria enriched on polyethylene terephthalate (PET) as the sole carbon source. Using 99 metagenome-assembled genomes (MAGs) from a 180-day PET-enrichment experiment (NCBI BioProject **PRJNA1081682**), a comparative resistome analysis across three environments was performed.

The primary hypothesis was that seawater-derived PET-degrading MAGs carry ARG profiles significantly different from terrestrial MAGs and could serve as indicator taxa for specific ARG classes. ARGs were detected using two independent pipelines (AMRFinderPlus and RGI with the CARD database), and statistical analysis was performed in R, including Fisher exact tests, indicator species analysis, PERMANOVA, and Kruskal-Wallis tests.

**Key finding:** No significant differences in ARG class distribution, total ARG load, or ARG richness were detected between the three environments. This suggests that 180 days of enrichment on PET drove convergence of the resistome, potentially overwriting initial environmental signatures. This result contrasts with studies of mature environmental plastispheres, where the environment is the dominant driver of ARG diversity.


## Dependencies

### Bioinformatics Tools

| Tool | Version | Purpose | Environment |
|:---|:---|:---|:---|
| Prodigal | 2.6.3 | Protein-coding gene prediction | `amr_pet` |
| AMRFinderPlus | 3.12.8 | ARG detection (protein input) | `amrfinder_env` |
| RGI | 6.0.3 or 6.0.8 | ARG detection with CARD database | `rgi_env` |
| DIAMOND | 2.1.11 | Fast alignment for RGI | `rgi_env` |
| seqkit | 2.8.2 | FASTA/FASTQ manipulation | `amr_pet` |
| R | 4.3.3 | Statistical analysis | `amr_pet` |

### R Packages

- `tidyverse`
- `vegan`
- `indicspecies`
- `igraph`
- `lavaan`

## Environment Setup

### 1. Create Conda Environments

Three separate environments are used to avoid dependency conflicts:

```bash
# Environment for Prodigal, seqkit, and R
conda create -n amr_pet -c conda-forge -c bioconda \
    python=3.10 prodigal=2.6.3 diamond=2.1.11 seqkit=2.8.2 r-base=4.3.3 -y

# Environment for AMRFinderPlus
conda create -n amrfinder_env -c conda-forge -c bioconda \
    ncbi-amrfinderplus=3.12.8 -y

# Environment for RGI
conda create -n rgi_env -c conda-forge -c bioconda -c defaults \
    rgi=6.0.3 -y

# AMRFinderPlus database
conda activate amrfinder_env
amrfinder -u

# CARD database for RGI
conda activate rgi_env
wget https://card.mcmaster.ca/latest/data -O card_data.tar.gz
tar -xvf card_data.tar.gz
rgi load --card_json card.json --local
```

NCBI PRJNA1081682 (99 MAGs)
        │
        ▼
Prodigal (amr_pet) ──► all_mags_proteins.faa
        │
        ├──► AMRFinderPlus (amrfinder_env) ──► amrfinder_results_rerun.tsv
        │
        └──► RGI + DIAMOND (rgi_env) ──► rgi_results.txt
        │
        ▼
Contig → MAG mapping (mag_contig_mapping_full.csv)
        │
        ▼
Source labeling (metadata.csv)
        │
        ▼
R analysis (amr_pet):
  • MAG × ARG Class matrix
  • Fisher exact tests (seawater vs terrestrial)
  • Indicator species analysis (multipatt)
  • Bray-Curtis PERMANOVA + PCoA
  • Kruskal-Wallis on total ARG load and richness
  • Gene-level Fisher tests
        │
        ▼
Results (CSV + PNG)
