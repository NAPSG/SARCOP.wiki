## Summary
After an incident wraps up, we are tasked with archiving the data to ensure it is accessible and available for reference and analysis. To do this, we created a script and workflow that will take the data from the master hosted feature layer and append it into a separate archive feature layer. This way we do not need to delete the feature layer or worry about modifying view definitions. 

When we archive data, the script will copy data from the v10 master layer to the archive layer, create a geodatabase of that incident's data that includes attachments, place a link to that layer into the incident area feature that is being archived, and delete the data out of the v10 layers.

Archived data follows this criteria:
- The start date of every feature falls between the Incident Start Date and Incident End Date fields in the incident area.
- All features are stamped with the incident it is coming from, using the Incident Name from the incident area.
- The feature is marked as "No" or "Yes - Remove from Map" in the Recycle Bin field 

Note on the Structure Hazard layers and Search coverage: This data is also archived and sent to its respective layers, following the same criteria as above. This data is NOT exported to a geodatabase.

## Scripts
Primary archive script https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=3d82bd5090a541429b73d284e6316a82
Ther may be changes here and there to it, but this is the most up to date version.

Base Original Archive script
https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=ae38dee18ef243a2b4f062ffef5cd398. 
This does not create a geodatabase, does not archive the structure hazard layers, and this tool backs up attachments into the archive database.

## Archive Data Workflow
General workflow for archiving data
1. Sign into the admin_sargeo account
2. Use the Intel Manager to add an End Date for the incident. I usually use the day  I archive/ am told to archive as the end date. Double check the incident name has not changed then you completed this. If it did, take steps to either change it back, or pull the data into Pro and run a few field calculations to make sure all data has the same incident name. Incidents are named in the following schema:
	Yyyymmdd <state abb> <Incident name or label> <Unique ID>
	Ex: 20250704 TX Flood Event
3. Use the Pre-Archive dashboard  https://sargeo.maps.arcgis.com/home/item.html?id=80818c03a22146ebbfab47df9bc8a2d2 to ensure all data has the correct and the same incident name across all features within the incident. The easiest way to do this is to make sure that numbers of features match across the Attribute and Spatial integers in the Pre-Archive dashboard.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/8cfb0b47-d632-49ab-8bb4-590df8604533" />

	- The top row shows the data that has been stamped with the incident name you are filtering by. The bottom row is running a spatial filter.
	- If these numbers match, all data in the incident has been stamped with the correct incident name and the archive will work as expected.
	- If they do not match, use the other tally tabs to narrow down what is missing. The easiest way to fix these discrepancies is going through Pro

4. Using the same workflow and dasboard, use the "Worksites, Tracks, & Logs" Tab, and the "Segments, Divisions, & Branches" tab to check the numbers of all the other layers

5. Open the Archive script https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=3d82bd5090a541429b73d284e6316a82. Go into Files\Home\Incident_Archive and delete the folder entirely. It may or may not be there and if it is not, skip this step. This folder appears when we make GDB exports of incidents.
<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/44e939ff-c352-404f-9b5f-ecb3c7720b38" />


6. Click Run and Run All. Allow script to run until the form appears (it may take a minute as it grabs all the libraries)

7. Check the FEMA Deployment checkbox if FEMA teams or IST was deployed to this incident. If not, keep it unchecked.
8. Keep the GDB Backup box checked if you want to make a geodatabase archive of this incident. Generally, if an incident has only the Incident Area, you do not need to make a gdb of it. Otherwise, keep this checked.
	
9. Select the incident you are looking to archive and click Archive. Let it run completely.

10. When done, go into the Archive Dashboard in SARCOP https://experience.arcgis.com/experience/cc735fd3219b4799b72574c614c49d13/page/Archive-Dashboard and filter by the incident you just archived. Check the numbers between the pre-archive dashboard and the archive dashboard to ensure they match.
	- If they don't, continue to step 10
	
11. Download the geodatabase that was created and make sure feature counts match to the pre-archive dashboard. Also make sure that all expected layers are present and check for attachments.
	- If numbers don't match in step 9, see if your overall numbers match between the geodatabase and the pre-archive dashboard. If they do, then there is some miscommunication between the feature layer and archive. 
	- If no numbers match, you might want to delete all data from this incident from the archive and double check the master layer that all data is stamped and falls between the start and end date of the incident
	
12. If all numbers match and all looks good, return to the Archive script and follow similar steps in the form to delete the data.

13. Go to ArcGIS Online Content and search for the incident you just archived. Delete all old backups of incident and ensure delete protection is turned on for the incident gdb. It should be on already.

14. Move the final GDB to the Incident Archive folder in AGOL

15. Check the Mater layer in Pro and make sure no data lingers from the incident. The main place would be data marked as "Send to Recycle Bin = Yes Delete Forever".

## Troubleshooting
If you have problems, try these troubleshooting steps
- Delete any files in both Daily Backups folder and Incident Archive folders, then run tool again
- If numbers mismatch, check start on missing features and incident name on missing features

## Related issues

## BLUF Steps
These are the same steps as above but are quicker to read and don't provide as much detail. For doing multiple incidents, the first incident start at #1, for any subsequent start at #6.
1. Sign into the **admin_sargeo** account
2. Use the **Intel Manager** to add an **End Date** for the incident.
3. **Make sure this didn't change the incident name**
4. Use Pre-Incident Archive to check numbers between attribute and Spatial queries across all layers
	- If all looks good, continue
	- If numbers are off, pull data into Pro and modify data as needed
5. Open **Archive script**
6. **Delete** Files\Home\Incident_Archive folder if it exists
7. Click **Run** and **Run All**
8. **Check/ uncheck** the GDB and FEMA deployment checkboxes as needed
9. **Add the incident** you want to archive into the dropdown and **click the Archive Button**. Let it run
10. When done, **go into the Archive Dashboard** in SARCOP and **filter** by the incident you just archived. 
11. **Check** the numbers between the **pre-archive dashboard** and the **archive dashboard** to ensure they match.
12. **Download** the geodatabase that was created and make sure **feature counts match** to the pre-archive dashboard. 
13. Check that **all expected layers are present** and check for attachments.
14. If all numbers match and all looks good, **return to the Archive script** and **follow similar steps in the form to delete the data**.
15. Go to **ArcGIS Online Content and search** for the incident you just archived. **Delete all old backups** of incident and **ensure delete protection is turned on** for the incident gdb. It should be on already.
16. **Move** the final GDB to the Incident Archive folder in AGOL
17. **Check the Mater layer** in Pro and make sure **no data lingers from the incident**. The main place would be data marked as "Send to Recycle Bin = Yes Delete Forever".