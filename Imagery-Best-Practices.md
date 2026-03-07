This initial entry is from Tim Mahon and NY-TF1 on 05/14. Please add updates as you see fit.

# Overall Imagery Workflow 
We will be utilizing a master group layer for post-event imagery. It will be in all SARCOP web maps in advance, allowing us to update the group layer in one location and update all web maps. More info on Group Layers https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/group-layer-items-a-new-way-to-bring-your-layers-together
![image](https://github.com/user-attachments/assets/ba028b49-ce7d-4123-b809-712b00059a9f)

## 1 Acquire Imagery
NOTE: Be aware of where imagery is hosted. If it is on an ArcGIS Server, test performance and scalability, whereas tile layers hosted in ArcGIS Online are less prone to issues. WMTS from NWS are usually performant but always test before adding to Group Layer. 

We are always trying to get the best available imagery for search and rescue purposes and ignore what is not useful. 

![Justin Adams - Sensor Data](https://github.com/user-attachments/assets/94a1f251-88f5-4a73-8ded-4bcd9d365349)

Courtesy of Justin Adams - CRASAR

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

### NearMap
We are able to access NearMap both pre-event and post-event imagery through a partnership with the Response Geospatial Office. NearMap has a "map browser" that can be used to explore imagery (https://apps.nearmap.com/maps) and NAPSG Team members have access to this. They also have an API (WMS) that can be used to make a feature layer - the FEMA RGO usually does this so check with Devon M first.
<img width="2192" height="1184" alt="image" src="https://github.com/user-attachments/assets/eb8ce080-c5c6-468a-895a-21a571486edc" />

### Civil Air Patrol (CAP)
CAP is capable of both geotagged photos and Ortho imagery. They will typically be requested by a State and mission assigned by a FEMA Region. 
- Geotagged Images are uploaded to a feature layer and consumed in SARCOP (add link here)
- Ortho Imagery feature layers are published on a per-incident basis and shared via the FEMA RGO.

### GIC/Vexcel
Coming soon

### WorldView Satellite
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
* Open a web map with the appropriate Group Layer Item
* SARCOP Deployment Imagery Group Layer Item: (https://sargeo.maps.arcgis.com/home/item.html?id=185f657c6b024ed291a70f2f41fffb5d) 
* SARCOP Sandbox Imagery Group Layer Item: (https://napsg.maps.arcgis.com/home/item.html?id=0ac26a4fe1ca4d8099ae7c602b6c1970)
* Use the "Add" button in the web map to find your post-event imagery item in ArcGIS Online via search or the item id (preferred). If there is no group item and you've been sent an ArcGIS REST URL or WMTS, use the "Add Layer from URL" option.
* Save the Group Layer Item (see screenshot)
* Update the appropriate web maps by taking the Group Layer out and adding back in, make sure it is at the bottom of the layer list
* Ensure the layer is shared with the appropriate SARCOP Groups (or with Everyone if needed for Sandbox)
* Naming convention - what is it? (Aerial, Satellite, sUAS) + where is it? (Three Rivers MI) + when is it (yyyymmdd) + who is it (NearMap, NOAA, Boone County, etc) + resolution in cm (if known). If you end up with many layers, consider subgroups for Satellite, Aeria, sUAS, etc). Example - Aerial Three Rivers MI 20260307 NearMap
* Always put highest resolution in the highest order of TOC so the user sees the best available data on top. 
<img width="545" height="329" alt="image" src="https://github.com/user-attachments/assets/3de2c88a-f564-4be9-bf81-6737e9d45134" />
<img width="976" height="560" alt="image" src="https://github.com/user-attachments/assets/0a3374bc-5f79-4060-addd-142d8be7e7a6" />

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

# Future Considerations
* ArcGIS Notebook to update web maps when Group Layer Item is updated?
* Esri to make Group Layers dynamic?