
*CSI 2300 Mini Data Analysis exploring Rollingstone500 (data on published music). Including data cleaing, ggplots, linear models and tables.

*Repository:
  *Mini Data 2.Rproj-> the project
  *mini-data-analysis-deliverable-2.qmd -> all code for analysis
  *mini-data-analysis-deliverable-2.md -> the rendered mark down file of mini data analysis
  *dat-> contains the different data sets I could choose from
  *utput-> CSV (of calculated means) and RDS (of linear model)
  *README.md-> this file
  

*Open MiniData2 in R studio, follow mini-data-analysis-deliverable-2.qmd, packages needed to run code: "tidyverse", "moderndive", "diversedata", "readr", and "here"


 

Generative AI Clausde was used to 
help me complete  this assignment in the following ways. 

1.I had an error in creating my regression table. I had put in the data "music_means" instead of the model I had created. Claude caught that get_regression_table() was reading only data and therefore could not produce the correct table.

2.I have never worked with the here package before, Clause showed me the format for saveRMD--saveRDS(YOURMODEL, here(FILE, YOURMODEL.rds)) and readRDS -- readRDS(here(FILE, YOURMODEL.rds)) as well as for when writing the csv with here.

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 