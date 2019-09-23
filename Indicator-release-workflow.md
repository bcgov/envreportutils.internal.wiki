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
* Archive the old data set by saving a copy of the previous iteration (ie csv and metadata file). Save this to a local location. In the BC data catalogue Archive add a new record and save the previous version of data (you saved in the previous step). This includes: 
                ○ Add resources ( select the files) 
		○ For small data sources:  Dcatalogue Data store
		○ Resource update - Unplanned 
		○ Resources Type - Data 
* Add the new data to the BC data Catalogue. Log into data catalogue and click the spanner button to change record. 
* Update the text to reflect the newest year or date of update. (ie change 2017 to 2018, etc.) and update the latest datasets. 
* Test you can access both the previous and new data sets. 
	
## 5) Update Github 
* update script to reflect data pulled directly from the data catalogue, committ and push latest to github. 





 Finalise Github repro - Pull request for branch in github to merge into master 
* Shift from Dev site to "real" site. 
* tweet the latest data release. 

Data catalogue 
	- Pull down the old data and catalogue
	- Change record (log in and use spanner) udaate the text 
	- Save the old archieve data to XXXXXXXX
	
	- Update the data record (manage on the top row) - upload the new csv and edit the years etc . 
	- Ie data and metadata record. 
	- In the BC data cataloge Archieve 
		○  add the data and metadata tables: 
	
		○ Add resources ( select the files) 
		○ For small data sources: use Dcatalogue Data store
		○ Resource update - Unplanned 
		○ Resources Type - Data 
		

Github : 
Ensure the files are all commmitted. 
Update to the data on the bc data catalogue 
Run script to double check the outputs 
Commit
Pull request 


Release by command  line 
Check the date of release on print version $MONTH) 
$ git pull 
$ git tag -a "Update2019" -m "2019 up to date with 2017 data" 
$ git push origin 

Delete branch 



Indicator page : 
Update everything onto the development site.
Generate a print version and save with the html link 


Move to the test server file by file 
Soe_wwwt 
Check all the links and the print version download option .
Archieve the previous version by saving that here XXXXXXXpickaxe susteainabailiyu  

Clean up the old versions from dev and test site. 
Check there is no old stuff in the 

Upload the sustainability folder to the web- 

 
