# Team Name Script - 26d85f
https://sargeo.maps.arcgis.com/home/item.html?id=30fe39ea7e1f4a3d833bdd74e926d85f

**Steps to run**
When we run team name script, follow these steps:
* Make sure no notebooks are running at the same time
* Make sure optimize layers is **OFF** for tracks and no other optimization is running (Check on Master feature service)
* Make sure no spatial indices are running on master service
* Return to the script and run it completely by clicking Run and Run All Cells

**After Run Checks**
* Save Quickcapture project (to load in new team names)
* Make sure optimize is **off** for tracklogs
* Test data collection in Field Maps and Quickcapture. Ensure you can collect and submit tracklogs, and ensure they appear as expected in SARCOP

### Troubleshooting
**Team name script fails on tracklogs**
* I have noticed sometimes the tracklogs will time out. I don't have a specific fix for this, other than run the team name script again
* If this happens, document error code with screenshots, and make sure to test track collection afterwards

**Unable to submit tracklogs**: Error will likely say "Unable to submit features" in Field Maps and Quickcapture.
* Document every single step we did with running the script and troubleshooting as thoroughly as possible
* Go into the Master feature layer and turn OFF optimize layers for Tracklogs and any other relevant layers. Document the state of the optimization before flipping any switches.
* Test collection. If you are still unable to, turn optimize back on, then off again and test collection. In theory this will do a few changes to the JSON and hopefully jiggle the handle enough to fix the issue.
* If you still cannot submit tracklogs, contact Esri Premium Support to contact DevOps.
Issue can be found here https://github.com/NAPSG/SARCOP/issues/789

**Cannot create editable views**
* This is likely from the JSON edit messing with the "Enable Layer Overrides". To fix this, follow the steps in the Resolution section of the last comment in this issue https://github.com/NAPSG/SARCOP/issues/655. This will not impact the service overall and is safe to do at any time.
* Once this fix is done, test by creating a new editable view and try editing by sharing it to the SARGeo group, then editing the data with an outside account, such as an Ops account from any task force.

# Attribute Stamping Script - ecc1dc
https://sargeo.maps.arcgis.com/home/item.html?id=6de58f618e3449a484c543c63aecc1dc
This script looks for features with a NULL incident name and fills it in with the intersecting incident area name if it intersects with one. This is meant to catch data that was submitted without an incident area. This script does not look at all features and determine if there has been a change in incident name, only looking for features without that field filled in. It is on a scheduled task that runs once every hour.

# Daily Incident Backup Notebook - e8c49f
https://sargeo.maps.arcgis.com/home/item.html?id=a2e5fa3e86ff4984825ead04ebe8c49f

# SARGeo Username Creation Notebook - f9777c
https://sargeo.maps.arcgis.com/home/item.html?id=53fec9b9c4984c01826e63b393f9777c
This script utilizes an input CSV, the same one typically used to create new usernames in the SARGeo hub, to create new usernames, reset passwords, assign users to the correct group based on their role, assign tracker licenses, and add users to the Tracker view. Below are steps on how to use the script.

A few things to note before you go into the script:
- Use the username template to make sure all fields are complete. If any field is missing data the script will fail.
- The User Type should be Mobile Worker for all users, then their access to data is based on the organization Role.
- The password in the CSV is the FINAL password for the login. The script has a hardcoded temperary password it uses before it is changed to the password in the CSV.

Running the script follows these steps: 
1. Sign in with the admin_sargeo account
2. Find the second cell that say "Select This Cell" and click on it so it is selected. This is important to do for step 4.
3. Click on Files. In the dialog box on the left that opens, click 'home', then Choose file to upload at the bottom.
4. Upload the CSV with the new usernames. Once uploaded, click on the '+' icon to the right of the file to add it to the script. Because you had the specified cell in step 2 selected, it will be placed into the script at the correct place.
5. Click the Cell tab in the second row at the top of the page and click Run All. From there the script will run everything and create the usernames, reset passwords, assign credits (0 by default), assign user type, and add them to the tracker view.
6. Once complete, double check the usernames have been added to the right group, have the correct user type, and have been added to the Tracker view. Also spot check passwords by logging into a few of the new logins.
7. When done do NOT save the script. Close out of it without saving.

# Daily Backup Full SARCOP Script V3 - 9a4809
https://sargeo.maps.arcgis.com/home/item.html?id=a4403e20272e4c218b145c41319a4809
