Welcome to the BRAINSPACE wiki.

# Overview of scripts 

All scripts used to perform the analyses and data visualization presented in the BRAINSPACE article are included here. All data input into these scripts is located in the BRAINSPACE project hosted by the [EBRAINS Knowledge Graph](https://doi.org/10.25493/SZ0M-EE6) (images and Nutil output) and in the IHC&RNAseqIntegration folder in this Github repository. 

All scripts were created and run using RStudio version 4.0.0 (2020-04-24) -- "Arbor Day".

`CompileNutilOutput_IntermediateRegions.R` 

**Purpose**: This script contains the necessary code to compile the individual Nutil files output per stain, brain, registration type, and regional report (custom regions). The naming conventions of folders used in this script match the BRAINSPACE EBRAINS directory structure. Set the working directory to the location where all the BRAINSPACE EBRAIN data was downloaded (parent folder containing the CKT-1_stain subfolders, underlined in red in the attached screenshot). Compiled stain load data is then organized into wide and long formats and differentiated by registration type (RG: QuickNII only registration or NL: QuickNII and VisuAlign registration). 









