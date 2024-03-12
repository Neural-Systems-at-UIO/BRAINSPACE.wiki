## `CompileQCAlignOutput.R`

### Purpose:

This script contains the necessary code to compile the QCAlign output used in the inter-user reliability test performed and presented in the manuscript. This script reads in all of the stat.txt files exported by each rater and calculates percent accuracy, inaccuracy, and uncertainty per intermediate hierarchy custom region, rater, and brain. This script also contains the code to summarize the QCAlign output and calculate the average accuracy, inaccuracy, and uncertainty score per region.

### Input files

This script reads in all individual QCAlign output stat.txt files that were exported by all raters who participated in the inter-user reliability test described in the manuscript. A total of 36 files are compiled using this code. The raw QCAlign output data is located on the [EBRAINS portal](https://doi.org/10.25493/SZ0M-EE6).

### Output files: 

* 'QCAlign_InterRaterTest.csv': a .csv file that compiles all regional results of accuracy, inaccuracy, and uncertainty scores per region, rater, and brain. This data is organized in the long format with regions as the row headers and columns for region, QCAlign Measure (Status), Total number of makers per status, accuracy, inaccuracy, and uncertainty scores per region/Rater(User)/and Brain.

* ‘Averaged", status, "Score_byStructure.csv’:  a .csv file that summarizes the compiled QCAlign stat output of all regional results of accuracy, inaccuracy, and uncertainty scores per region, rater, and brain by Structure (region). The “status” is dependent on which measure is evaluated in the script.  

### Application in Manuscript:

The QCAlign output was summarized by brain region and represented in Figure 3a and Supplemental Figure 2a-c.
