## `CompileNutilOutput_IntermediateRegions.R`

### Purpose:

This script contains the necessary code to compile the individual Nutil files output per stain, brain, registration type, and regional report (custom regions). The naming conventions of folders used in this script match the BRAINSPACE EBRAINS directory structure. Set the working directory to the location where all the BRAINSPACE EBRAIN data was downloaded (parent folder containing the CKT-1_stain subfolders, underlined in red in the attached screenshot). Compiled stain load data is then organized into wide and long formats and differentiated by registration type (RG: QuickNII only registration or NL: QuickNII and VisuAlign registration).

[[https://github.com/Neural-Systems-at-UIO/BRAINSPACE/blob/main/Images/FileStructure.png|alt=FilStructure]]


### Input files:

The input files for this script can vary according to which data the user is interested in. The user can compile:

1. Individual raw summary data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN-03-14-16_03_QuickNII_Pilot_CustomRegions_All.csv and CKT-1-NeuN-03-14-16_03_Pilot_CustomRegions_All.csv) 

2. Individual repopulated summary files with slices deemed as too damaged to quantify removed (see Supplemental Table to see which sections were deemed too damaged) data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotQNIISliceRMDamage.csv and CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotSlice_RmDamage.csv)

3. Summary files per stain that consist of all the individual repopulated summary files with slices deemed as too damaged to quantify removed. This option requires the following files to be downloaded from Github but replaces the need for the user to run lines 12-141.

Files to download: "CustomRegistration_AB1-42_RM.csv", "CustomRegistration_NeuN_RM.csv", "CustomRegistration_GFAP_RM.csv", "CustomRegistration_Iba1_RM.csv", and "CustomRegistration_Thionine_RM.csv"

The current script is structured to compile individual repopulated summary files with slices deemed as too damaged to quantify removed. If the user wanted to read in the raw data the “data_id” identifier should be changed from “_PilotQNIISliceRMDamage.csv” and “_PilotSlice_RmDamage.csv” to “_QuickNII_Pilot_CustomRegions_All.csv” and “_Pilot_CustomRegions_All.csv”.

### Output files:

If compiling individual summary files via option 1 or 2 listed above (the user is running lines 12-136), output files include .csv files that compile all the summary files for all brains per stain. 

Files output per stain:
* 'CustomRegistration_', stain, '_Wide.csv': a .csv file that has all Brain.IDs as the column names and the intermediate hierarchy custom regions as the row names. Listed Brain.IDs have a suffix of either RG or NL depending on whether the cells below are the stain load quantified QuickNII alone or QuickNII and VisuAlign registration.
* 'CustomRegistration_', stain, '_RM', '.csv': a .csv file that has all intermediate hierarchy custom regions as the row names and the Brain.IDs as the column names. Listed regions have a suffix of either RG or NL depending on whether the cells below are the stain load quantified QuickNII alone or QuickNII and VisuAlign registration.
* 'CustomRegistration_', stain, '_Long_RM.csv': a .csv file that has all intermediate hierarchy custom regions as the column names and the Brain.IDs as the row names. Listed Brain.IDs have a suffix of either RG or NL depending on whether the cells below are the stain load quantified QuickNII alone or QuickNII and VisuAlign registration.

After line 141 the following files are created:
* NL_IntermediateCustomRegions_Load_Slice_RM.csv: a .csv file that subsets only the load values quantified via QuickNII and VisuAlign registration for all stains combined. This file as all intermediate hierarchy custom regions as the row names and the Brain.IDs as the column names. Intermediate hierarchy custom regions per stain are listed with the stain name listed as a suffix after the region name. Strain, Age.Harvested, Sex, and 5XFAD genotype metadata are appended to the regional stain load data.
* 'NLvsRG_IntermediateCustomRegions_Load.csv': a .csv file that lists all regional load values in the long format with Brain.IDs are the row headers and columns indicating the metadata, region, stain, registration type (RG or NL), and load percentage per registration type.
* NL_IntermediateCustomRegions_long_sliceRM_all.csv: a .csv file that lists all regional load values in the long format with Brain.IDs are the row headers and columns indicating metadata, the region, stain, and load percentage quantified after QuickNII and VisuAlign registration. 
* 'IntermediateCustomRegions_Load_byRegistrationType.csv': a .csv file that lists all regional load values in the long format with Brain.IDs are the row headers and columns indicating metadata, the region, stain, and load percentage quantified after QuickNII and VisuAlign registration (Load.Percentage_NL) and load percentage quantified after QuickNII registration only (Load.Percentage_RG).

### Application in Manuscript: 

These output files are used to plot the data shown in Figures 3b, 4a-b, and subset to run the correlations in Figure 5d, and in Supplemental Figure 3. This script generates the following files that are subsequently used as input source files in `ANOVA_Wilcoxon_Statistics.R` to perform the statistics analyses represented in Figure 4a: CustomRegistration_AB1-42_RM.csv, CustomRegistration_AB1-42_RM.csv, CustomRegistration_GFAP_RM.csv, CustomRegistration_Iba1_RM.csv, CustomRegistration_NeuN_RM.csv, CustomRegistration_Thionine_RM.csv, and IntermediateCustomRegions_Load_byRegistrationType.csv files. 

The output of the `ANOVA_Wilcoxon_Statistics.R` script was also published as Supplemental Data 3 (comparison between load values generated using QuickNII alone vs using QuickNII and VisuAlign) and Supplemental Data 4 (comparison between load values from 6m animals vs 14m animals).

## `ANOVA_Wilcoxon_Statistics.R`

### Purpose:

This script contains code to run the statistical analyses included in the manuscript. The first part of the script runs a type 2 Anova to detect age and strain-related differences in stain load output from QuickNII and VisuAlign registration among 5XFAD animals. The second part of the script runs a Wilcoxon test to detect significant differences in stain load between the output from QuickNII-only registration versus QuickNII and VisuAlign registration. 

### Input files:

Datasets output from the `CompileNutilOutput_IntermediateRegions.R` script are read into this script to perform statistical analyses. The input files contain regional stain load. The input files are: ‘IntermediateCustomRegions_Load_byRegistrationType.csv ‘and ‘NLvsRG_IntermediateCustomRegions_Load.csv’.

### Output files:

* "LoadxAgexStrain_AnovaResults_AllRegions.csv": a .csv file with raw output from the ANOVA test
* "AllStain_NL_LoadxAgexStrain_AnovaResults_FDRCorrected.csv": ": a .csv file with output from the ANOVA test after false discovery rate (FDR)-corrected p-value adjustment
* 'RegionalRegistrationTypeComparison_Wilcoxon_AllSex_’age’.csv': a .csv file with raw output from the Wilcoxon test comparing regional registration output by ‘age’. Two files should be created, one from subsetting the 6m data and running the code, and another after subsetting and running the code with the 14m data.
* 'RegionalRegistrationTypeComparison_Wilcoxon_AllSex_’age’_FDRCorrected.csv':  a .csv file with FDR-corrected p-values output from the Wilcoxon test comparing regional registration output by ‘age’. Two files should be created, one from subsetting the 6m data and running the code, and another after subsetting and running the code with the 14m data.

### Application in Manuscript: 

ANOVA results are integrated to add the appropriate significance asterisk in Figure 4a. Wilcoxon results are included in the supplementary table 6 as a reference to indicate which regions are significantly impacted by the additional nonlinear warping performed in VisuAlign. The output of the `ANOVA_Wilcoxon_Statistics.R`  script was also published as Supplemental Data 3 (comparison between load values generated using QuickNII alone vs using QuickNII and VisuAlign) and Supplemental Data 4 (comparison between load values from 6m animals vs 14m animals).




 
