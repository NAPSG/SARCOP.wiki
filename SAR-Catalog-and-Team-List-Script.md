Updating Team Name domains in the Sandbox and Deployment requires the Team to be listed in the [SAR Catalog External View](https://napsg.maps.arcgis.com/home/item.html?id=30958e0139874f87ad26a9ab645216c3) (NAPSG Org).  There are three common conditions under which the SAR Catalog entry is approached:

### The Team themselves can complete a S123 form themselves:
1. Verify entry
2. Run Notebooks
3. Save QC Projects
4. Verify domain update in QC

### You complete entry for them but have limited information:
1. Enter the Team manually in the [SAR Catalog Master Feature Layer](https://napsg.maps.arcgis.com/home/item.html?id=184846818628476aa14d90eae7a36095) using Pro or the [USAR Catalog Add Team Template](https://napsg.sharepoint.com/:x:/s/NSARGC/EYEYgmzoBFtPt8CIphizgNoBng2cu92EbqR3pWoxqp_zlw?e=JVCHQo)
2. Verify entry in the SAR Catalog External View
3. Run Notebooks
4. Save QC Projects
5. Verify domain update in QC

### Bulk add Teams using the [USAR Catalog Add Team Template](https://napsg.sharepoint.com/:x:/s/NSARGC/EYEYgmzoBFtPt8CIphizgNoBng2cu92EbqR3pWoxqp_zlw?e=JVCHQo)
1. Update Data in the SAR Catalog Master Feature Layer
2. Verify entries in the SAR Catalog External View
3. Run Notebooks
4. Save QC Projects
5. Verify domain update in QC

### If using Pro or the USAR Catalog Add Team Template, you must complete the following:
1. Hide This Entry = No
2. Task Force Designation (display value)
3. Sponsoring Agency (display value)
4. State or Territory
5. Agency Type
6. Y/X location

# Where to Access Team Name Domain Update Script?

## SARGeo Org (Deployment)
Go to Notebooks > Shared Notebooks (if logged in as other than admin_sargeo) > Open

![image](https://github.com/user-attachments/assets/1fdcd027-1eb2-4c01-9f96-826a979a2c17)

## NAPSG Org (Sandbox)
Go to Notebooks > Shared Notebooks (if logged in as other than nsargc_napsg) > Open

![image](https://github.com/user-attachments/assets/441f9f69-bf06-435a-8b82-cba6380da8bd)

# How does the script work?
In both instances, the notebook:
1. Connects to the US&R Catalog External View
2. Connects to the Deployment or Sandbox Master
3. Connects to Waypoints, Worksites, Logistics Points, and Tracklogs
4. Connects to Structural Hazards Evaluation Form
5. Queries, sorts, de-duplicates, and makes a list of de-duplicated Team Names
6. Cleans the data: reformats names, updates the LastEditDate, sets the coded value, sorts them alphabetically, updates the JSON
7. Prints either a successful result or an error

If successful, you should see 'The layer's definition was updated successfully!" for each layer

![image](https://github.com/user-attachments/assets/addd0dc9-0d5a-4f42-adb3-886f715aceb9)

# How to Run
## Run Notebook x2
Select Run > Run All Cells

<img width="945" alt="image" src="https://github.com/user-attachments/assets/7be89070-5ae5-4c81-ac28-29e5f75eeac0" />

You must run both the Sandbox Notebook (NAPSG) and the Deployment Notebook (SARGeo)

## 'Save' Each QC Project

Go to QuickCapture > Open QC project > Click 'Save'

This will push an update to the project.  This must be done for both projects!

## Notebooks

[TeamNameDomainNotebookDEPLOYMENT.ipynb](https://github.com/pjdohertygis/SARCOP/blob/c7cf23e8b24cef47dd6a21d5bf4ed97e9a35cc66/TeamNameDomainNotebookDEPLOYMENT.ipynb)

[TeamNameDomainNotebookSANDBOX.ipynb](https://github.com/pjdohertygis/SARCOP/blob/c7cf23e8b24cef47dd6a21d5bf4ed97e9a35cc66/TeamNameDomainNotebookSANDBOX.ipynb)
