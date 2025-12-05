# Migration barrier dataset
Dataset of calculated migration barriers over a wide range of electrode and solid electrolyte materials that have been explored for battery applications. The dataset is part of the work, "A literature-derived dataset of migration barriers for quantifying ionic transport in battery materials" by Reshma Devi, Avaneesh Balasubramanian, Keith Butler, and Gopalakrishnan Sai Gautam, that is published on Scientific Data at this [DoI](https://doi.org/10.1038/s41597-025-06196-x). A pre-print of the manuscript can be found on [arXiv](https://arxiv.org/abs/2508.06459). Data compiled in this repository is also available on [Zenodo](https://doi.org/10.5281/zenodo.17240095).

The json file contains the complete data and each entry has 11 keywords. The description for each keyword is as follows

| **S.No** | **Tags**         | **Description**                                               |
|---------:|------------------|---------------------------------------------------------------|
| 1        | jid              | Unique JSON ID                                                |
| 2        | structure_ini    | Initial configuration of the migration path                  |
| 3        | structure_fin    | Final configuration of the migration path                    |
| 4        | target           | Reported *Eₘ*                                                 |
| 5        | formula          | Chemical composition                                          |
| 6        | crystal_class    | The crystal class                                             |
| 7        | sys_name         | A unique system name                                          |
| 8        | space_group      | Space group                                                   |
| 9        | XC               | XC functional used for the NEB calculation in literature      |
| 10       | bibtex           | Citation of the research article in `bibtex` format          |
| 11       | calc_metadata    | DFT calculation metadata from the corresponding study        |

*Table: Description of each tag associated with the datapoints in the Em dataset.*

# Contributing to Migration Barrier Dataset

Thanks for your interest in improving the dataset! 🎉  
This repo hosts a curated collection of migration barriers for battery-relevant materials in JSON format.

## Ways to contribute
- Add **new barrier entries** (computed).
- **Improve metadata** (provenance, methods, uncertainties).

## Ground rules
- Data is licensed under **CC BY 4.0**; code under **MIT** (see `LICENSE`).

## Before you start (Required?)
- Check the [open issues](../../issues) and [discussions](../../discussions).
- For substantial additions, open an issue first to discuss scope and format.
- Ensure you have Git LFS installed if you add large files (structures, NEB images).

## Data format (must-read)
  ## Required Information

  - **Structural details** of the system under study  
  - **Exchange–Correlation (XC) functional** used  
  - **Relaxed and unrelaxed structures** of the endpoint configurations (in VASP or Pymatgen structure object format)  
  - **NEB and Relaxation Calculation Details**
      - **Software and version** used  
      - **Pseudopotentials** applied  
      - **Convergence criteria** for both NEB and DFT relaxations  
      - **Energy cutoff**, **k-point density**, and **spacing between periodic images**  
      - **Converged NEB output files** and/or **minimum energy pathway data**  
      - **Calculated energy barrier value**
  - **doi** - if it is published elsewhere

## How to add a new entry

* Fork the repo [more information](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
* Create a new branch
* Create a new file at `data/entries/<newname>.json`. 
 * Include required fields. Convert the data into the format specified, corresponding to the 11 keyword description (see above)
 * Open a new pull request  


In case you use our dataset in your work, we will appreciate a citation to our manuscript that is currently available at [DoI](https://doi.org/10.1038/s41597-025-06196-x).
