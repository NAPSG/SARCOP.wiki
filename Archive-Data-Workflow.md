## Summary
After an incident wraps up, we are tasked with archiving the data to ensure it is accessible and available for reference and analysis. To do this, we created a script and workflow that will take the data from the master hosted feature layer and append it into a separate archive feature layer. This way we do not need to delete the feature layer or worry about modifying view definitions. 

When we archive data, the script will copy data from the v10 master layer to the archive layer, create a geodatabase of that incident's data that includes attachments, place a link to that layer into the incident area feature that is being archived, and delete the data out of the v10 layers.

Data that is archived is all data between the Start Date and End Date of the incident area, has the same incident name as the incident area, and the Recycle Bin field is marked as either "No - Keep on Map" or "Yes - Remove From Map". data marked with "Yes - Delete Forever" is not archived.
## Scripts
Primary working script is the "Working Archive Scirpt Plus Structures Layers". While we are still actively working on it right now, this script is the most up to date and working as expected.

https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=3d82bd5090a541429b73d284e6316a82

Base Archive script is located here https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=ae38dee18ef243a2b4f062ffef5cd398. This does not create a geodatabase and backs up attachments into the archive database
## Archive Data Workflow
General workflow for archiving data
1. Use the Pre-Archive dashboard to ensure all data has the correct and same incident name across all features within the incident
2. Complete an end date for the incident you are looking to archive.
3. Open the Archive script. Go into Files\Home\Incident Archive and delete any record in that folder
4. Click Run and Run All. Allow script to run until the form appears (it may take a minute)
5. Check the FEMA Deployment checkbox if FEMA teams or IST was deployed to this incident. If not, keep it unchecked.
6. Select the incident you are looking to archive and click Archive. Let it run.
7. When done, go into the Archive Dashboard in SARCOP and filter by the incident you just archived. Check the numbers between the pre-archive dashboard and the archive dashboard to ensure they match
8. Download the geodatabase created and make sure feature counts match to the pre-archive dashboard.
9. If all numbers match and all looks good, return to the Archive script and follow similar steps in the form to delete the data.
## Troubleshooting
If you have problems, try these troubleshooting steps
- Delete any files in both Daily Backups folder and Incident Archive folders, then run tool again
- If numbers mismatch, check start on missing features and incident name on missing features
## Related issues