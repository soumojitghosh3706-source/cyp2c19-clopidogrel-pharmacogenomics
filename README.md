<p align="center">
  <img src="figures/project_banner.png" alt="CYP2C19*2 and Clopidogrel Pharmacogenomics Research Banner" width="100%">
</p>

# Pharmacogenomic Analysis of CYP2C19*2 and Its Impact on Clopidogrel Response

**A study of genetic variation, population distribution and clinical implications**

![Research](https://img.shields.io/badge/Research-Pharmacogenomics-blue)
![Gene](https://img.shields.io/badge/Gene-CYP2C19-purple)
![Variant](https://img.shields.io/badge/Variant-rs4244285-orange)
![Drug](https://img.shields.io/badge/Drug-Clopidogrel-green)

[![Preprints.org](https://img.shields.io/badge/Preprints.org-10.20944%2Fpreprints202612.2396.v1-orange)](https://doi.org/10.20944/preprints202612.2396.v1)
[![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.25201933.svg)](https://doi.org/10.5281/zenodo.25201933)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5749--3079-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0007-5749-3079)
---

## Overview

This research project investigates the pharmacogenomic relationship between the **CYP2C19*2 (rs4244285)** genetic variant and the antiplatelet drug **clopidogrel**.

Clopidogrel is an inactive prodrug that requires metabolic activation by cytochrome P450 enzymes, including CYP2C19. The CYP2C19*2 allele is a no-function variant associated with abnormal pre-mRNA splicing and reduced CYP2C19 enzyme activity.

This project integrates molecular genetics, population genetics and clinical pharmacogenomics to investigate how CYP2C19*2 may influence clopidogrel metabolism and therapeutic response.

## Research Objectives

- Investigate the molecular mechanism of CYP2C19*2.
- Understand the role of CYP2C19 in clopidogrel metabolic activation.
- Analyse CYP2C19*2 allele frequencies across different populations.
- Compare population-level findings from gnomAD, 1000 Genomes and HGDP.
- Examine clinical implications using CPIC pharmacogenomic recommendations.

## Research Workflow

| Stage | Investigation |
|---|---|
| 01 | Clopidogrel mechanism of action |
| 02 | CYP2C19*2 variant and abnormal RNA splicing |
| 03 | Population allele-frequency analysis |
| 04 | CYP2C19 metabolizer phenotypes |
| 05 | CPIC clinical recommendations |

## Scientific Figures

### Molecular Mechanisms

**Figure 1. Platelet activation and inhibition by clopidogrel**

![Platelet mechanism](figures/mechanisms/figure_01_platelet_mechanism.jpg)

**Figure 2. Metabolic activation of clopidogrel**

![Clopidogrel metabolism](figures/mechanisms/figure_02_clopidogrel_metabolism.jpg)

**Figure 3. CYP2C19*2-associated abnormal pre-mRNA splicing**

![CYP2C19 splicing](figures/mechanisms/figure_03_cyp2c19_splicing.jpg)

### Population Frequency Analysis

**Figure 4. CYP2C19*2 allele frequency across gnomAD ancestry groups**

![gnomAD frequencies](figures/population/figure_04_gnomad_frequencies.png)

**Figure 5. CYP2C19*2 allele frequency across selected South Asian populations**

![South Asian frequencies](figures/population/figure_05_south_asian_frequencies.png)

**Figure 6. CYP2C19*2 allele frequency across selected HGDP populations**

![HGDP frequencies](figures/population/figure_06_hgdp_frequencies.png)

## Population Analysis

Three population datasets were examined:

| Dataset | Population analysis |
|---|---|
| gnomAD | Broad genetic ancestry groups |
| 1000 Genomes | Selected South Asian populations |
| HGDP | Selected Central and South Asian populations |

### Key Findings

| Population dataset | Highest observed allele frequency |
|---|---:|
| gnomAD – South Asian | 32.03% |
| Selected South Asian – Sri Lankan Tamil | 42.35% |
| Selected HGDP – Sindhi | 33.33% |

These values represent allele frequencies, not carrier prevalence or individual clinical risk.

## Clinical Significance

CYP2C19*2 is a no-function allele. Individuals carrying CYP2C19 loss-of-function alleles may have reduced clopidogrel activation.

The 2022 CPIC guideline provides genotype-guided recommendations for selecting antiplatelet therapy, particularly in acute coronary syndrome and percutaneous coronary intervention settings.

Alternative P2Y12 inhibitors, such as prasugrel or ticagrelor, may be considered for intermediate and poor metabolizers when clinically appropriate and when no contraindications exist.

## Repository Structure

```text
cyp2c19-clopidogrel-pharmacogenomics/
│
├── README.md
├── CITATION.cff
├── LICENSE
│
├── report/
│   └── research_report.pdf
│
├── data/
│   ├── README.md
│   ├── raw/
│   └── processed/
│       ├── gnomad_frequencies.csv
│       ├── south_asian_frequencies.csv
│       └── hgdp_frequencies.csv
│
├── figures/
│   ├── mechanisms/
│   └── population/
│
└── docs/
    ├── methodology.md
    ├── references.md
    ├── variant_information.md
    └── clinical_interpretation.md
```

## Research Documentation

| Document | Description |
|---|---|
| [Research Methodology](docs/methodology.md) | Study design, population analysis and frequency calculation |
| [Variant Information](docs/variant_information.md) | CYP2C19*2 molecular characteristics and functional consequences |
| [Clinical Interpretation](docs/clinical_interpretation.md) | Clinical evidence and CPIC prescribing recommendations |
| [References and Data Sources](docs/references.md) | Scientific publications and database resources |
| [Population Data Documentation](data/README.md) | Dataset organization, data dictionary and limitations |

## Research Report

The complete research report is available here:

📄 **[Read the Pharmacogenomic Research Report](report/CYP2C19_Preprint_v1.pdf)**

## Limitations

- Population datasets have different sampling designs and ancestry classifications.
- Small sample sizes can affect allele-frequency estimates.
- Allele frequency should not be interpreted as carrier prevalence.
- Population frequency alone cannot predict an individual's clinical response.
- Clinical interpretation requires consideration of the complete CYP2C19 diplotype and treatment context.

## References

1. Lee et al. (2022). CPIC Guideline for CYP2C19 Genotype and Clopidogrel Therapy. [DOI: 10.1002/cpt.2526](https://doi.org/10.1002/cpt.2526)
2. Mega et al. (2009). Cytochrome P-450 polymorphisms and response to clopidogrel. [DOI: 10.1056/NEJMoa0809171](https://doi.org/10.1056/NEJMoa0809171)
3. 1000 Genomes Project Consortium (2015). A global reference for human genetic variation. [DOI: 10.1038/nature15393](https://doi.org/10.1038/nature15393)
## License
This project’s original research documentation, written content, and original figures are licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to share and adapt these materials, provided appropriate credit is given and changes are indicated.

Third-party materials, datasets, and figures remain subject to their respective licenses and terms of use.

License: https://creativecommons.org/licenses/by/4.0/
## Author

**Soumojit Ghosh**

B.Sc. Biotechnology (Honours with Research)  
St. Xavier's College (Autonomous), Burdwan  
The University of Burdwan

## Preprint & Archived Data

- **Preprint (Preprints.org, v1):** [https://doi.org/10.20944/preprints202612.2396.v1](https://doi.org/10.20944/preprints202612.2396.v1) ([Direct page](https://www.preprints.org/manuscript/202612.2396/v1))
- **Data & Analysis Archive (Zenodo):** [https://doi.org/10.5281/zenodo.25201933](https://doi.org/10.5281/zenodo.25201933)
- **Preprint PDF (mirror, v1):** [report/CYP2C19_Preprint_v1.pdf](report/CYP2C19_Preprint_v1.pdf)
- **Author:** Soumojit Ghosh — St. Xavier's College (Autonomous), Burdwan, The University of Burdwan | [ORCID: 0009-0007-5749-3079](https://orcid.org/0009-0007-5749-3079)

## How to Cite

> Ghosh, S. (2026). Population Distribution and Clinical Pharmacogenomic Implications of *CYP2C19\*2* (rs4244285) for Clopidogrel Response. *Preprints.org*. https://doi.org/10.20944/preprints202612.2396.v1

**Data Archive:**

> Ghosh, S. (2026). *cyp2c19-clopidogrel-pharmacogenomics*. Zenodo. https://doi.org/10.5281/zenodo.25201933

### BibTeX

```bibtex
@article{ghosh2026cyp2c19,
  author  = {Ghosh, Soumojit},
  title   = {Population Distribution and Clinical Pharmacogenomic Implications of {CYP2C19*2} (rs4244285) for Clopidogrel Response},
  journal = {Preprints.org},
  year    = {2026},
  month   = dec,
  doi     = {10.20944/preprints202612.2396.v1},
  url     = {[https://www.preprints.org/manuscript/202612.2396/v1](https://www.preprints.org/manuscript/202612.2396/v1)},
  note    = {Preprint}
}
```
