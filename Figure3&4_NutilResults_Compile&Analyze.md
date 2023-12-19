`CompileNutilOutput_IntermediateRegions.R`

**Purpose:**

This script contains the necessary code to compile the individual Nutil files output per stain, brain, registration type, and regional report (custom regions). The naming conventions of folders used in this script match the BRAINSPACE EBRAINS directory structure. Set the working directory to the location where all the BRAINSPACE EBRAIN data was downloaded (parent folder containing the CKT-1_stain subfolders, underlined in red in the attached screenshot). Compiled stain load data is then organized into wide and long formats and differentiated by registration type (RG: QuickNII only registration or NL: QuickNII and VisuAlign registration).

**Input files:**

The input files for this script can vary according to which data the user is interested in. The user can compile:

1. Individual raw summary data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN-03-14-16_03_QuickNII_Pilot_CustomRegions_All.csv and CKT-1-NeuN-03-14-16_03_Pilot_CustomRegions_All.csv) 

2. Individual repopulated summary files with slices deemed as too damaged to quantify removed (see Supplemental Table to see which sections were deemed to damaged) data files from each stain/brain/registration type/regional report (ex: CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotQNIISliceRMDamage.csv and CKT-1-NeuN_CustomRegions_CKT-1-NeuN_PilotSlice_RmDamage.csv)

3. Summary files per stain that consist of all the individual repopulated summary files with slices deemed as too damaged to quantify removed. This option requires the following files to be downloaded from Github but replaces the need for the user to run lines 12-141.

* Files to download: "CustomRegistration_AB1-42_RM.csv", "CustomRegistration_NeuN_RM.csv", "CustomRegistration_GFAP_RM.csv", "CustomRegistration_Iba1_RM.csv", and "CustomRegistration_Thionine_RM.csv"

Note: The current script is structured to compile individual repopulated summary files with slices deemed as too damaged to quantify removed. If the user wanted to read in the raw data the “data_id” identifier should be changed from “_PilotQNIISliceRMDamage.csv” and “_PilotSlice_RmDamage.csv” to “_QuickNII_Pilot_CustomRegions_All.csv” and “_Pilot_CustomRegions_All.csv”.
 
