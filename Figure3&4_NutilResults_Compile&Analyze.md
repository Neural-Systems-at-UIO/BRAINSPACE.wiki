`CompileNutilOutput_IntermediateRegions.R`

**Purpose:**

This script contains the necessary code to compile the individual Nutil files output per stain, brain, registration type, and regional report (custom regions). The naming conventions of folders used in this script match the BRAINSPACE EBRAINS directory structure. Set the working directory to the location where all the BRAINSPACE EBRAIN data was downloaded (parent folder containing the CKT-1_stain subfolders, underlined in red in the attached screenshot). Compiled stain load data is then organized into wide and long formats and differentiated by registration type (RG: QuickNII only registration or NL: QuickNII and VisuAlign registration).

**Input files:**

The input files for this script can vary according to which data the user is interested in. The user can compile:

1. Individual raw summary data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN-03-14-16_03_QuickNII_Pilot_CustomRegions_All.csv and CKT-1-NeuN-03-14-16_03_Pilot_CustomRegions_All.csv) 

2. Individual repopulated summary files with slices deemed as too damaged to quantify removed (see Supplemental Table to see which sections were deemed too damaged) data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotQNIISliceRMDamage.csv and CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotSlice_RmDamage.csv)

3. Summary files per stain that consist of all the individual repopulated summary files with slices deemed as too damaged to quantify removed. This option requires the following files to be downloaded from Github but replaces the need for the user to run lines 12-141.

Files to download: "CustomRegistration_AB1-42_RM.csv", "CustomRegistration_NeuN_RM.csv", "CustomRegistration_GFAP_RM.csv", "CustomRegistration_Iba1_RM.csv", and "CustomRegistration_Thionine_RM.csv"

The current script is structured to compile individual repopulated summary files with slices deemed as too damaged to quantify removed. If the user wanted to read in the raw data the “data_id” identifier should be changed from “_PilotQNIISliceRMDamage.csv” and “_PilotSlice_RmDamage.csv” to “_QuickNII_Pilot_CustomRegions_All.csv” and “_Pilot_CustomRegions_All.csv”.

**Output files:**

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

 **Application in Manuscript:** 

These output files are used to plot the data shown in Figures 3b, 4a-b, and subset to run the correlations in Figure 5.

 
