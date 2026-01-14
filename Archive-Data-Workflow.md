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
1. Use the Pre-Archive dashboard https://sargeo.maps.arcgis.com/home/item.html?id=80818c03a22146ebbfab47df9bc8a2d2 to ensure all data has the correct and the same incident name across all features within the incident. The easiest way to do this is to make sure that numbers of features match across the Attribute and Spatial integers in the Pre-Archive dashboard.
2. Complete an end date for the incident you are looking to archive. Then double check the incident name has not changed then you completed this. If it did, take steps to either change it back, or pull the data into Pro and run a few field calculations to make sure all data has the standard incident name.
3. Open the Archive script. Go into Files\Home\Incident_Archive and delete the folder entirely. It may or may not be there and if it is not, skip this step.
4. Click Run and Run All. Allow script to run until the form appears (it may take a minute)
5. Check the FEMA Deployment checkbox if FEMA teams or IST was deployed to this incident. If not, keep it unchecked.
6. Keep the GDB Backup box checked if you want to make a geodatabase archive of this incident.
    - Generally, if an incident has only the Incident Area, you do not need to make a gdb of it. Otherwise, keep this checked.
7. Select the incident you are looking to archive and click Archive. Let it run completely.
8. When done, go into the Archive Dashboard in SARCOP and filter by the incident you just archived. Check the numbers between the pre-archive dashboard and the archive dashboard to ensure they match.
8. Download the geodatabase that was created and make sure feature counts match to the pre-archive dashboard. Also make sure that all expected layers are present and check for attachments.
9. If all numbers match and all looks good, return to the Archive script and follow similar steps in the form to delete the data.
10. Go to ArcGIS Online Content and delete old backups of incident and ensure delete protection is turned on for the incident gdb. It should be on already.

## Troubleshooting
If you have problems, try these troubleshooting steps
- Delete any files in both Daily Backups folder and Incident Archive folders, then run tool again
- If numbers mismatch, check start on missing features and incident name on missing features

## Related issues