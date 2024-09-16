# Summary 

This workflow describes steps to update an existing Environmental Reporting indicator with additional data. For example annual updates of greenhouse gas emissions (sustainability indicator). The steps are broken in to data preparation, analysis and data visualization, reporting and release sections.

## 1) Data Preparation, Analysis and Data Visualization
* Obtain newest data
* Create a new branch on github repository (ie Updates_2024)
* Adjust R script to input additional data and push to github

Note: there are some useful data prep scripting already completed for many indicators. These can be found on the envreportbc github page under
[snippets](https://github.com/bcgov/envreportbc-snippets)

* Finalize figures and text (easy!) 
* Review outputs with client/ data custodian.

## 2) Reporting 

* Update HTML output on the wwwd development site (ie. question.bcgov\envwwwd\soe\indicators\sustainability\ ) 
* Update the Rmd file with HTML text and static map plots.
* Generate and embed dynamic visualization (e.g., Shiny App or R Markdown visualization) as iFrame
* Generate final pdf version and save to print_version folder (ie. question.bcgov\envwwwd\soe\indicators\sustainability\print_ver) 
* Generate final svg figures and save to images folder (question.bcgov\envwwwd\soe\indicators\sustainability\images)

## 3) Approvals and Release

* Get approval from ED (EPD) and partnering ED and ADM(s) if required
* Get approval from GCPE (matthew.borghese@gov.bc.ca current contact - 2024/09/16)

## 4) Update HTML DEV to TEST
* remove any old or testing files from development site and test all links and outputs. 
* Move files from development to test server (question.bcgov\envwwwd to question.bcgov\envwwwt). (helpful to shift files individually to ensure no testing code):
  - main html file
  - (optional) visualization file (html) or folder
  - image files in `images/`
  - print version in `print_ver/`
* check all the links and the print version download option.

## 5) Update Gov 2.0 Pages (CMS lite QA environment). 

* In CMSlite: create a new asset by uploading the print version of the previous iteration. 
* Update Previous Reports and Indicators page:
  - In the content tab navigate to the **previous reports and indicators page**. Update the previous years hyperlink to link to the asset you created above. Add a row for the newest release and add a hyperlink to the indicator site. 
* Update the Topic page; (i.e. sustainability for ghg emissions)
  - Add (or move to the top) link to new/updated indicator with publication year
* Update the Home page side bar (Latest Updates)
  - - Add (or move to the top) link to new/updated indicator with publication year
* Check links (these will show link to previous as you have not yet published to the dev site).

## 6) Update data catalogue

* Log into [data catalogue](https://logon7.gov.bc.ca/clp-cgi/int/logon.cgi?flags=1000:1,0&TARGET=$SM$https%3a%2f%2fapps%2egov%2ebc%2eca%2fint%2feas%2flogin%2ejsp) and click the spanner button to change record.
* Archive the old data set by saving a copy of the previous iteration (ie csv and metadata file). Save this to a local location. In the BC data catalogue Archive add a new record and save the previous version of data (you saved in the previous step). This includes: Add resources ( select the files), for small data sources:  catalogue Data store,  Resource update - Unplanned, Resources Type - Data. 
* Add the new data to the BC data Catalogue. Log into data catalogue and click the spanner button to change record. 
* Update the text to reflect the newest year or date of update. (ie change 2017 to 2018, etc.) and update the latest datasets. 
* Test you can access both the previous and new data sets. 

## 7) Update GitHub 

* Update script to reflect data pulled directly from the data catalogue, run script to double check the outputs. Commit and push latest edits to github.
* Clean up `README.[R]md`
* Ensure all files are up-to-date on github repo.  *** check the dates on release document ***
* Create a pull request and merge to master.
* Create a release note via command line: 
```
$ git pull 
$ git tag -a "Update2019" -m "2019 up to date with 2017 data" 
$ git push origin 
```
* Delete branch 

## 8) Publish HTML site (TEST to PROD)
* move files from question.bcgov\envwwwt to answer.bcgov\envwww (question to answer server)
* update to the level of folder required: i.e. sustainability folder.

## 9) Publish Gov2.0 pages (CMSLite
* Publish asset (previous version's print version PDF).
* Publish Previous Reports and Indicators page
* Publish Home page (right column box - Latest Updates)
* Publish Topic page

## 10) save copy of github files on 
* save a copy of the latest release in the indicator folder on pickaxe: ie: 
_O:\Operations ORCS\Indicators\sustainability\GHGemissions\2019\ghg-emissions-indicator_ ) 

## 11) Spread the word: 
* email notification to the ADM and anyone else involved. 
* tweet the latest release. 	
