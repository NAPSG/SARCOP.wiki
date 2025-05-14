This initial entry is from Tim Mahon and NY-TF1 on 05/14. Please add updates as you see fit. 
One suggestion is we may want to just make one "Master" SARCOP Imagery Group Layer that we keep in all web maps at all times, save a copy when an incident wraps up and then wipe it clean for the next incident.

# When new imagery becomes available 
NOTE: Be aware of where imagery is hosted. If it is on an ArcGIS Server, test performance and scalability, whereas tile layers hosted in ArcGIS Online are less prone to issues. WMTS from NWS are usually performant, but always test before adding to Group Layer. 
* Ensure the layer is shared with the appropriate SARCOP Groups (or with Everyone if needed for Sandbox)
![image](https://github.com/user-attachments/assets/c37a2c84-5ad1-4a31-9e6e-94b29e0225e8)
* Open Imagery Group Layer, add the new tile layer
* Save the Group Layer Item 
* Save the Imagery Staging Map 
* The Group Layer Items don't refresh automatically across web maps 
* Remove the Group Layer Item from existing maps 
* Add the updated Group Layer Item (should be the same item), drag to bottom of the table of contents

# Common post-event imagery sources
## NOAA Post-Hurricane Imagery
* Find the "incident" application, for example https://storms.ngs.noaa.gov/storms/milton/index.html#9/27.788/-82.526
* Copy the WMTS URL from the About button, then se the "Web Service" tab 
![image](https://github.com/user-attachments/assets/ff8e0899-a250-47d4-be54-fad10e46e174)
* Add to web map with Imagery Group Layer (add screenshot)
* Add to Group Layer
* Save to Group Layer
* Remove from all web maps and add back in

## GIC/Vexcel
Coming soon

## NearMap
Coming soon

## WorldView
Coming soon


# Preparing drone imagery
* Receive geoTIFF from sUAS team 
* Or make it ourselves with Pix4D React 
* Load geotiff to blank map in ArcPro 
* Create Map Tile Package (14-21 Zoom Level used for exercise) 
* Could have gone with 14-20 zoom level 
* Use MIXED as type – mix of JPEG and PNG to get benefits of transparency and size 
* Upload Map Tile Package to AGOL as Tile Layer  
* We used this naming scheme: yyyymmdd_type_location_unitid 
* Add to Sandbox or Deployment Group Layer and click "Save to Layer"
* Update the appropriate web maps by taking the Group Layer out and adding back in, make sure it is at the bottom of the layer list. 

# When Incident is complete
* Save a copy of the Group Layer Item for Archive purposes
* Clear out the Master Group Layer Item for the next incident

# Further Testing: 
* Esri enabling refreshing on Group Layer Items 
* Create and share the Tile Layer directly from ArcGIS Pro 
* I was getting an error indicating tile layers created like this had to be a basemap and not part of the Group Layer Item 
* Notebook to Remove/Re-Add Group Layer Item based of AGOL ID to desired Web Maps 

The value here comes from only having to add/refresh one Group Layer item in each map as opposed to configuring multiple groups of imagery.