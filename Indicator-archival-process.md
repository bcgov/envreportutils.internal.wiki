Archive an indicator when it is no longer being maintained, has been replaced by a newer indicator, or should no longer appear as an active indicator on Environmental Reporting.
# 1. Update CMS Lite (QA)
## Create archived asset
* Upload the print PDF version of the indicator as a new asset in CMS Lite.
## Update Previous Reports and Indicators page
* In the **Content** tab, navigate to the **Previous Reports and Indicators** page. 
* Update the archived link to point to the archived PDF asset. 
* If the indicator is not listed, add a new row. 
* Add “**(Archived)**” to the indicator title.
## Update Topic page
* Remove the link to the archived indicator from the relevant topic page (i.e. Sustainability for Greenhouse Gas Emissions)
## Verify
* Confirm that all links are working and that no broken links remain.
# 2. Archive Files (Production to Pickaxe)
## Archive published indicator files
* Move files from answer.bcgov\envwww (answer server) to the appropriate indicator folder on Pickaxe: e.g., _I:\SOE\Operations ORCS\Indicators\plants_animals\Native Vertebrate/2014_
## Archive source files
* Save a copy of the latest Github release in the same Pickaxe folder.
* Include any supporting files required to reproduce the indicator.