# Summary 

This workflow describes steps to update an existing state of environment indicator with additional data. For example annual updates of greenhouse gas emissions (sustainability indicator). This is broken in to data preparation, analysis and data visualization, reporting and release sections.

## 1) Data Preparation, Analysis and Data Visualization
* Obtain newest data
* Create a new branch on github repository (ie Updates_2019)
* Adjust R script to input additional data and push to github

Note: there are some useful data prep scripting already completed for many indicators. These can be found on the envreportbc github page under
[snippets ](https://github.com/bcgov/envreportbc-snippets)

* Finalize figures and text (easy!) 
* Review outputs with client/ data custodian

## 2) Reporting 

* Update R-markdown report (Github repo)
* Update www development site material 

1. Update HTML output on the wwwd development site (ie. wwwd.env.gov.bc.ca\envwwd\soe\indicators\sustainability\ ) 
2. Generate final pdf version and save to print_version folder (ie. envwwd\soe\indicators\sustainability\print_ver) 
3. Generate final svg figures and save to images folder (envwwd\soe\indicators\sustainability\images) 

* Update data catalogue with latest data (Add detail) 

## 3) Release
* Advice GESEPE of new data output  
* Finalise Github repro - Pull request for branch in github to merge into master 
* Shift from Dev site to "real" site. 
* tweet the latest data release. 



 
