# Summary 

This workflow describes steps to update an existing State of Environment indicator with additional data. For example annual updates of greenhouse gas emissions (sustainability indicator). The steps are broken in to data preparation, analysis and data visualization, reporting and release sections.

## 1) Data Preparation, Analysis and Data Visualization
* Obtain newest data
* Create a new branch on github repository (ie Updates_2019)
* Adjust R script to input additional data and push to github

Note: there are some useful data prep scripting already completed for many indicators. These can be found on the envreportbc github page under
[snippets ](https://github.com/bcgov/envreportbc-snippets)

* Finalize figures and text (easy!) 
* Review outputs with client/ data custodian.

## 2) Reporting 

* Update HTML output on the wwwd development site (ie. wwwd.env.gov.bc.ca\envwwd\soe\indicators\sustainability\ ) 
* Update the Rmd file with HTML text and static map plots.
* Generate final pdf version and save to print_version folder (ie. envwwd\soe\indicators\sustainability\print_ver) 
* Generate final svg figures and save to images folder (envwwd\soe\indicators\sustainability\images) 

* Update data catalogue with latest data (Add detail) 

## 3) Release
* Advice GCPE of new data output  
* Finalise Github repro - Pull request for branch in github to merge into master 
* Shift from Dev site to "real" site. 
* tweet the latest data release. 



 
