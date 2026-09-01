Admin ExB: https://experience.arcgis.com/experience/ecc7a315c386429fa15c3cd2840c9f6c
Script location: https://sargeo.maps.arcgis.com/home/notebook/notebook.html?id=d9ecaf041287445da302aa3c192decdf
The data in the ExB is a mix of deployment and sandbox to keep the app as stable as I can while testing. The data being analyzed is all Sandbox data.

## Key Changes:
### Analysis Hierarchy

### Previous workflow:
The analysis box was drawn around the entire incident. The tool would then attempt to run the analysis on search segments first; if none were available, it fell back to divisions, then branches, and finally the whole incident area if none of those existed.

### Why it changed:
Divisions and branches were increasingly being drawn at the county level, often regardless of whether that area would actually be searched. This produced inflated, unrealistic coverage numbers. The change also responds to feedback from USAR teams asking for search coverage figures that reflect only areas actually searched or formally committed to being searched.

### New workflow:
Draw the analysis box ("the box") around only the specific area you want processed — not the entire incident.

The tool searches for segments that fall within both the incident area and the box.
If no segments are found within the box, the tool defaults to analyzing the entire box instead. This is why it's worth keeping boxes small and targeted — a large box that misses segments will get analyzed in full.
Multiple boxes can be drawn and analyzed in a single run.
Multiple incidents can also be run at once, but this currently has a known bug: the analysis will process the analysis box in both incidents without accounting for search segments.

Rationale: Search segments represent areas already committed to being fully searched, unlike divisions or branches, which may not reflect an actual search commitment.

Bypass = True: Skips the segment check and runs the analysis on the whole box directly.

<img width="657" height="741" alt="image" src="https://github.com/user-attachments/assets/69b5fdb8-bf57-490d-9251-df6293eb3ad0" />


### Analysis Layers & data queries
The previous iteration of the search coverage analysis used **all** waypoints and **all** tracklogs to determine if a structure has been searched. This could cause some operational issues as this would treat every waypoint, no matter if it is a structure, hazard, support, etc as a structure has been searched. To get a more accurate analysis, the waypoint source has been changed to the "Search Type View" that already filters out data that will not have a search component to it, then queries data further to only look at waypoints that has been searched with a primary, secondary, targeted, or K9 search type.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Waypoint Mission Type | Searched/ not   searched
-- | --
Not Searched | Not Searched
Recon | Not Searched
Hasty | Not Searched
Primary | Searched
Secondary high/   low | Searched
Targeted | Searched
K9 HRD | Searched
K9 LF | Searched



</div>

<!--EndFragment-->
</body>

</html>
Tracklogs are still using the same mobile view layer as before, however a query was added to matching the waypoints search type.
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Tracklog Search   Type | Searched/ not   searched
-- | --
Hasty | Not Searched
Primary | Searched
Secondary high,   low | Searched
Targeted | Searched
Canine | Searched
Recon(all) | Not Searched
Damage Obs | Not Searched
Other | Not Searched



</div>

<!--EndFragment-->
</body>

</html>
These are subject to change if needed.

### Incident Exposed Structures Layer
Local buildings layer analysis has been overhauled. In the past there was a separate window for inputting this info and it didn't work very well. Changes include adding the information as a field into the analysis box so it is a bit cleaner and multiple areas can be analyzed with different sources in each box. 

To use a local or incident specific building layer, select the "Incident specific exposed structures layer" option as the source type, and place the **ItemID** of that exposed stuctures layer into the "Local Building Footprint Layer Item ID". 

This exposed structure layer can be either a point or polygon layer.

<img width="858" height="824" alt="image" src="https://github.com/user-attachments/assets/df37ce79-3a80-4fe4-b67d-6807e615cfc8" />


If you select "Incident specific exposed structures layer" and no ID is placed, it can't be found, or there is problems using it for analysis, the script will default back to using Microsoft Building footprints

## Experience App Use
https://experience.arcgis.com/experience/ecc7a315c386429fa15c3cd2840c9f6c

1. To create an area to analyze, click Create New Analysis Area. A new window will open and allow you to draw a new area. If it selects an existing area, click on the arow on the top left of the Editor pane next to "Edit feature".

2. Click New Analysis Area and draw the polygon. Remember the analysis will stay within the incident area, so it is okay to spill outside as needed. The incident name will automatically be grabbed from the smart form.
<img width="1174" height="715" alt="image" src="https://github.com/user-attachments/assets/a5349cac-5a82-45d8-b7cf-cafaac0923ec" />

3. Select a Structure Source and give the area a name. If you use a local structure layer, select the "Incident Specific Exposed Structure Layer" and provide the item ID to the layer in the "Local Building Footprint Layer Item ID" field. Otherwise, select the structure layer you want to analyze.

4. Keep Area Status set as "Active" and click Create.

5. If you need to edit an area, find it in the Existing Analysis Areas list on the left. Select the Update Area button to edit. You can also click on an analysis area, and the area will be highlighted in the list.
<img width="2002" height="1001" alt="image" src="https://github.com/user-attachments/assets/967b1da1-1618-451b-8b42-cdc638903d68" />

6. Once an area has been created, go to the top of the app and click Run Analysis Tool to open the tool's interface. The tool will run on **all active analysis areas**. Selecting the checkbox to Upload to production will send the data to production and it will appear on the main search coverage dashboard, while leaving it unchecked will keep the data in the staging dashboard. 
<img width="1302" height="955" alt="image" src="https://github.com/user-attachments/assets/d4469255-c2cc-4945-a284-22d07a367232" />

7. Checking Bypass will analyze the whole analysis area, skipping the segment check mentioned previously.

8. Click Run to run the tool. It will take several minutes to run and complete. You can check the progress in the History tab. Wait until the tool is finished running.
<img width="624" height="421" alt="image" src="https://github.com/user-attachments/assets/b6dd3949-1e51-4c18-a2be-79dc7eba5405" />

9. Once complete you will get a message saying it either completed successfully, completed with warnings, or failed. Click on the run to view details.
<img width="623" height="425" alt="image" src="https://github.com/user-attachments/assets/a467dbf3-8674-4866-9731-787dfd29c6d2" />

In this case, the warning message is "Alternative text is missing on 10 image(s)". This error does not impact the tool, is a known issue, and can be ignored.

10. Close out of the Run Analysis Tool window and you can view the results on the map. You can also click on the respective dashboard to see the results.
<img width="1214" height="940" alt="image" src="https://github.com/user-attachments/assets/d8413ea8-d948-4528-84a3-3946793d7858" />
<img width="1289" height="739" alt="image" src="https://github.com/user-attachments/assets/3e8cf3ab-1a98-4293-8f64-3a56a85417bb" />

11. Unless you plan to keep using the same area for analysis, edit your area and change it to In-active.


