_This initial entry is from Tim Mahon and NY-TF1 on 05/14. Please add updates as you see fit. _
One suggestion is we may want to just make one "Master" SARCOP Imagery Group Layer that we keep in all web maps at all times, save a copy when an incident wraps up and then wipe it clean for the next incident.

# Create Initial Imagery Group Layer Item: 
* Receive geoTIFF from sUAS team 
* Or make it ourselves with Pix4D React 
* Load geotiff to blank map in ArcPro 
* Create Map Tile Package (14-21 Zoom Level used for exercise) 
* Could have gone with 14-20 zoom level 
* Use MIXED as type – mix of JPEG and PNG to get benefits of transparency and size 
* Upload Map Tile Package to AGOL as Tile Layer  
* We used this naming scheme: yyyymmdd_type_location_unitid 
* Add Tile Layer to Imagery Staging Map (Web Map) 
* Add to Group Layer within Imagery Staging Map 
* Save Group Layer as an independent AGOL item 
![image](https://github.com/user-attachments/assets/61a15d73-39b8-467a-a35e-10f12098a7e4)
* Save Imagery Staging Map 
* Share Group Layer Item to SARCOP group, it will ask to update sharing for appropriate Tile Layers 
* Add Group Layer Item to appropriate SARCOP maps 

# When new imagery becomes available: 
* Create new AGOL Tile Layers 
* Open Imagery Staging Map and add Tile Layers to Group Layer 
* Save the Group Layer Item 
* Save the Imagery Staging Map 
* The Group Layer Items don't refresh automatically across web maps 
* Remove the Group Layer Item from existing maps 
* Add the updated Group Layer Item (should be the same item) 

# Further Testing: 
* Esri enabling refreshing on Group Layer Items 
* Create and share the Tile Layer directly from ArcPro 
* I was getting an error indicating tile layers created like this had to be a basemap and not part of the Group Layer Item 
* Notebook to Remove/Re-Add Group Layer Item based of AGOL ID to desired Web Maps 

The value here comes from only having to add/refresh one Group Layer item in each map as opposed to configuring multiple groups of imagery.