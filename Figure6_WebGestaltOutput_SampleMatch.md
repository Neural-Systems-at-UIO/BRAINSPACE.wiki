## `Compile_WebGestaltResults_SampleMatch.R`

## Purpose: 

This script contains the code to compile the output results from the GSEA run on the web version of WebGestalt. The results output from WebGestalt are organized according to stain and non-age-adjusted or age-adjusted correlation output. 

## Input files: 

WebGestalt results per stain and age-adjusted or age-adjusted correlation output are located in the ‘FDR0.05’ folder that can be downloaded from GitHub. The parameters input into WebGestalt to receive this output are also include below (WebGestalt_InputParameters.png). 

[[https://github.com/Neural-Systems-at-UIO/BRAINSPACE/blob/main/Images/WebGestalt_InputParameters.png|alt=WebGestalt]]

WebGestalt was run according to these parameters for each stain and correlation method (age-adjusted and not age-adjusted). The file ReactomePA_PatenChildTable_v3.csv is also read into this script and is used to categorize the GSEA results according to parent Reactome pathways.

## Output files: 

WebGestaltOutput_SampleMatch_FDR005.csv

A .csv file with the normalized Enrichment Score output from the GSEA from in WebGestalt per stain and correlation adjustment (age-adjusted or non-age-adjusted). Individual Reactome pathways associated with each stain and correlation adjustment method are grouped according to the parent terms.

## Application in Manuscript: 

The file output from this script was used to generate the heatmap shown in Figure 6. 


