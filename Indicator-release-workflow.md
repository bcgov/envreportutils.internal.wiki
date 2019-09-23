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

## 3) Approvals and Release

* Get approval from ED (KMB) and partnering ED 
* Advice GCPE of new data output  

## 4) Update data catalogue

* Log into [data catalogue](https://logon7.gov.bc.ca/clp-cgi/int/logon.cgi?flags=1000:1,0&TARGET=$SM$https%3a%2f%2fapps%2egov%2ebc%2eca%2fint%2feas%2flogin%2ejsp) and click the spanner button to change record.
* Archive the old data set by saving a copy of the previous iteration (ie csv and metadata file). Save this to a local location. In the BC data catalogue Archive add a new record and save the previous version of data (you saved in the previous step). This includes: Add resources ( select the files), for small data sources:  catalogue Data store,  Resource update - Unplanned, Resources Type - Data. 
* Add the new data to the BC data Catalogue. Log into data catalogue and click the spanner button to change record. 
* Update the text to reflect the newest year or date of update. (ie change 2017 to 2018, etc.) and update the latest datasets. 
* Test you can access both the previous and new data sets. 
	
## 5) Update Github 

* Update script to reflect data pulled directly from the data catalogue, run script to double check the outputs. Commit and push latest to github. 
* Ensure all files are up-to-date on github repo.  *** check the dates on release document *** 
* Create a pull request and merge to master. 
* Create a release note via command line: 
$ git pull 
$ git tag -a "Update2019" -m "2019 up to date with 2017 data" 
$ git push origin 
* Delete branch 

## 6) Update Indicator Pages (CMS lite). 

* In CMSlite: create a new asset by uploading the print version of the previous iteration. 
* Publish asset. 
* In the content tab navigate to the **previous reports and indicators page**. Update the previous years hyperlink to link to the asset you created above. Add a row for the newest release and add a hyperlink to the indicator site. 
* Update the indicator landing page; (i.e. sustainability for ghg emissions).  
* Update the main page side bar (latest update). 
* Check links (these will show link to previous as you have not yet published to the dev site). 
* publish to cmslite

## 7) update HTML site
* remove any old or testing files from development site and test all links and outputs. 
* Shift from development to test server (Soe_wwwd to wwwt). helpul to shift files individually to ensure no testing code.  
* check all the links and the print version download option.
* log into production site (Andy T or Grace K currently have permissions). 
* update to the level of folder required: i.e. sustainability folder.  

## 8) save copy of github files on 
* save a copy of the latest release in the indicator folder on pickaxe: ie: 
_O:\Operations ORCS\Indicators\sustainability\GHGemissions\2019\ghg-emissions-indicator_ ) 

## 9) Spread the word: 
* email notification to the ADM and anyone else involved. 
* tweet the latest data release. 	
