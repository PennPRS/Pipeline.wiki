Welcome to the PennPRS Offline Pipeline wiki page!

# Overview

On this Github page, we present the offline version of [PennPRS](https://pennprs.org/), a cloud-based platform dedicated to online PRS model training.

To use the tool, please follow the instructions to download the required files and try our example code for different pipelines supported. Please refer to the paper or contact our team at pennprs@googlegroups.com for details.


# Contents

1. Installation

2. Single-Ancestry Analysis

  2.1. Single-Ancestry Analysis with Pseudo Training
  - C+T-pseudo
  - Lassosum2-pseudo
  - LDpred2-pseudo
  - PRS-CS-pseudo
  - Ensemble PRS combining PRS trained by different methods

  2.2. Single-Ancestry PRS Modeling with PPS-CS
  - PRS-CS-pseudo
  - PRS-CS-auto

  2.3. Single-Ancestry Analysis with Other Tuning-Parameter-Free Methods
  - LDpred2-auto
  - DBSLMM

3. Multi-Ancestry Analysis with Pseudo Training
  - PROSPER-pseudo
  - MUSSEL-pseudo
  - PRS-CSx-pseudo

4. Test Examples
 
  4.1. Overview
  
  4.2. Single-Ancestry Pseudo Training with C+T, LDpred2, and lassosum2

  4.3. Single-Ancestry PRS Training with PPS-CS
  - PRS-CS-pseudo
  - PRS-CS-auto

  4.4. Single-Ancestry with Other Tuning-Parameter-Free Methods
  - LDpred2-auto
  - DBSLMM

  4.5. Multi-Ancestry Analysis with Pseudo Training
  - PROSPER-pseudo
  - MUSSEL-pseudo
  - PRS-CSx-pseudo
  
  
</br>


The pipeline supports GWAS summary data-based PRS model development for:
  1. Approximately 1.2 million [HapMap3](https://www.broadinstitute.org/medical-and-population-genetics/hapmap-3) SNPs.
  2. Five [super populations](https://useast.ensembl.org/Help/View?id=171): European (EUR), African/African America (AFR), Hispanic/Latino/Admixed American (AMR), East Asian (EAS), and South Asian (SAS).
  
## Version History
- [ ] __April 2026:__  Fixed bugs and made the following major updates: 

(1) Added a new [mode](https://github.com/PennPRS/Pipeline/wiki/4) for evaluating trained PRS models based on user-provided individual-level data.
(2) Added a new [function](https://github.com/PennPRS/Pipeline?tab=readme-ov-file#query-data-with-pennprs), which allows users to directly query harmonized GWAS summary datasets from the GWAS Catalog or FinnGen.
(3) Added [Environment setup](https://github.com/PennPRS/Pipeline?tab=readme-ov-file#enviroment-set-up) to ensure all dependencies are available.
(4) Reorganized structure of the tutorial on the [Wiki](https://github.com/PennPRS/Pipeline/wiki) page, provided a `/test/` directory for [testing](https://github.com/PennPRS/Pipeline/wiki/4.-Test-Examples) with example data.
(5) Updated the DBSLMM pipeline to the latest V1.0 Version, which requires downloading an additional LD folder (see [SNP information file](https://github.com/PennPRS/Pipeline?tab=readme-ov-file#getting-started)).

- [ ] __November 2025:__  Updated code/Tuning-Parameter-Free.R.
- [ ] __January, 2025:__  The PennPRS offline pipeline was made available on Github.
</br>



## Contact
Please report questions and bugs on the Issues page or contact us at pennprs@googlegroups.com.


## Citation
Jin, J., Li, B., Wang, X., Yang, X., Li, Y., Wang, R., Ye, C., Shu, J., Fan, Z., Xue, F. and Ge, T., 2025. PennPRS: a centralized cloud computing platform for efficient polygenic risk score training in precision medicine. medRxiv, 2025-02. [Link](https://www.medrxiv.org/content/10.1101/2025.02.07.25321875v1)
