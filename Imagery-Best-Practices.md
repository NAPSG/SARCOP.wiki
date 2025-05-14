This initial entry is from Tim Mahon and NY-TF1 on 05/14. Please add updates as you see fit.

# Overall Imagery Workflow 
We will be utilizing a master group layer for post-event imagery. It will be in all SARCOP web maps in advance, allowing us to update the group layer in one location and update all web maps. More info on Group Layers https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/group-layer-items-a-new-way-to-bring-your-layers-together
![image](https://github.com/user-attachments/assets/ba028b49-ce7d-4123-b809-712b00059a9f)

## 1 Acquire Imagery
NOTE: Be aware of where imagery is hosted. If it is on an ArcGIS Server, test performance and scalability, whereas tile layers hosted in ArcGIS Online are less prone to issues. WMTS from NWS are usually performant but always test before adding to Group Layer. 

### sUAS Imagery
Details coming soon!

### NOAA Post-Hurricane Imagery
* Find the "incident" application, for example https://storms.ngs.noaa.gov/storms/milton/index.html#9/27.788/-82.526
* Copy the WMTS URL from the About button, then se the "Web Service" tab 
![image](https://github.com/user-attachments/assets/ff8e0899-a250-47d4-be54-fad10e46e174)
* Add to web map with Imagery Group Layer (add screenshot)
* Add to Group Layer
* Save to Group Layer
* Remove from all web maps and add back in

### GIC/Vexcel
Coming soon

### NearMap
Coming soon

### WorldView
Coming soon

## 2 Publish Layer 
In many cases your aerial or satellite imagery may already be hosted in ArcGIS Online or other web services, you can skip this step if so. 
### Preparing drone imagery
* Receive geoTIFF from sUAS team OR make it ourselves with Pix4D React 
* Load geotiff to blank map in ArcGIS Pro 
* Create Map Tile Package (14-21 Zoom Level used for exercise) 
* Could have gone with 14-20 zoom level 
* Use MIXED as type – mix of JPEG and PNG to get benefits of transparency and size 
* Upload Map Tile Package to AGOL as Tile Layer  
* We used this naming scheme: yyyymmdd_type_location_unitid 
* Add to Sandbox or Deployment Group Layer

## 3 Add to Group Layer
* Add to Master Group Layer
* SARCOP Deployment Imagery Group Layer Item: Coming soon 
* SARCOP Sandbox Imagery Group Layer Item: Coming soon
* Save the Group Layer Item
* Update the appropriate web maps by taking the Group Layer out and adding back in, make sure it is at the bottom of the layer list
* Ensure the layer is shared with the appropriate SARCOP Groups (or with Everyone if needed for Sandbox)

## 4 Remove/Add Group Layer
* The Group Layer Items don't refresh automatically across web maps 
* Remove the Group Layer Item from existing maps 
* Add the updated Group Layer Item (should be the same item), drag to bottom of the table of contents

## 5 Maps Updated! 
* Check SARCOP Apps to ensure your updates saved
* Notify IST/Task Forces!

## When Incident Is Complete
* Save a copy of the Group Layer Item for Archive purposes
* Clear out the Master Group Layer Item for the next incident

# Further testing
* Esri enabling refreshing on Group Layer Items 
* Create and share the Tile Layer directly from ArcGIS Pro 
* I was getting an error indicating tile layers created like this had to be a basemap and not part of the Group Layer Item 
* Notebook to Remove/Re-Add Group Layer Item based of AGOL ID to desired Web Maps 