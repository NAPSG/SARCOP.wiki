Documentation for Field Maps Configuration

![image](https://github.com/user-attachments/assets/626666d0-c41b-4cde-83a9-5f6554acabdb)


## Overview
- Editing enabled

## Forms
- Save json for Smart Forms below.
- 03/09/2025
[SARCOP Incident Feature Service v10 Master - a7625a_w_FORM.txt](https://github.com/user-attachments/files/19153067/SARCOP.Incident.Feature.Service.v10.Master.-.a7625a_w_FORM.txt)
- 03/10/2025
[SARCOP Incident Feature Service v10 Master - a7625a_w_FORM.txt](https://github.com/user-attachments/files/19166720/SARCOP.Incident.Feature.Service.v10.Master.-.a7625a_w_FORM.txt)

Search Segment Arcade Calculations

**Number of Structures** - This includes PR structures
> var itemIDStates = 'f2892077900c41e9982432898585933b'
> var prtlStates = Portal("https://www.arcgis.com")
> var StatesLayer = FeatureSetByPortalItem(prtlStates,itemIDStates, 0, ["GEOID"])
> //Use this if current states outline is swapped with above ID to include territory boundaries
> //var statesLayer = FeatureSetByName($map, "U.S. States & Equivalents", ["GEOID"])
> var InPR = First(Filter(statesLayer, 'GEOID = 72'))

> var SearchSegIntersect = Intersects($feature, InPR)

>  
> //CONUS building counts
> function CONUS () {
> var itemID = 'bb69f10baf334d4c935a0fb23d758f38'
> var prtl = Portal("https://www.arcgis.com")
> var buildings = FeatureSetByPortalItem(prtl,itemID, 0)
> var countBuildings_CONUS = Count(Intersects(buildings,$feature))
> return countBuildings_CONUS;  
> }

> //OCONUS building counts
> function OCONUS () {
>   var itemID_OCONUS = '6b4bd2c5734e471fbc51deb9c5f24298'
>   var prtl_OCONUS = Portal("https://www.arcgis.com")
>   var buildings_OCONUS = FeatureSetByPortalItem(prtl_OCONUS,itemID_OCONUS, 0)
>   var countBuildings_OCONUS = Count(Intersects(buildings_OCONUS,$feature))
>   return countBuildings_OCONUS;
> }


> if (SearchSegIntersect == true) {
>   return OCONUS()
> }
> else {
>   return CONUS()
> }
> 

**Acres**
`var SegArea = AreaGeodetic($feature, 'acres')
var roundedSegArea = Round(SegArea,1)
return roundedSegArea`

**Structures/Acre**
`var density = $feature.Number_of_Structures / $feature.Segment_Acres
return Round(density,2)`

**Length of Road Miles**
> var itemID = 'f42ecc08a3634182b8678514af35fac3'
> var prtl = Portal("https://www.arcgis.com")
> //Local Roads sublayer = 8//
> var lines = FeatureSetByPortalItem(prtl,itemID, 8)

> var relevantlines = Intersects($feature, lines);

> // count the overlapping lines
> var cnt = Count(relevantlines);

> // set the initial total length to 0
> var totlength = 0;


> if (cnt > 0) {
>     //  there are overlapping lines, loop through each line
>     for (var line in relevantlines) {
>         // intersect the line with the polygon
>         var lineint = Intersection(line, $feature);
>         // add the length to the total
>         totlength += LengthGeodetic(lineint, 'miles');
>     }    
> }

> return Round(totlength,1);

**Estimated Search Hours**
> //If Primary or Secondary Search//
> var searchtime = $feature.Number_of_Structures / ($feature.Number_of_Squads*$feature.Structures_Per_Squad_Hour)

> //IF Hasty Search//
> var hastytime = $feature.Length_Roads_Miles / ($feature.Number_of_Squads*$feature.Road_Miles_Squad_Hour)


>    if ($feature.mission_type == "hasty") {
>        return Round(hastytime,2);
>    } else if ($feature.mission_type == "primary") {
>        return Round(searchtime,2);
>    } else if ($feature.mission_type == "secondary_low") {
>        return Round(searchtime,2);
>    } else if ($feature.mission_type ==  "secondary_high") {
>        return Round(searchtime,2);
>    } else {
>        return null;
>    }


## Geofences
Not enabled for now (03/07/2025)
- We have tested enabling these with segments and most people did not like it. 
- We have also tested proximity to ICP, Staging and other POI - mixed results. 
- It has worked well with Severe Weather alerts but not sure it is worth the efforts.

## Offline
- In our Online map, we typically turn off sync for the feature layer so cannot take it offline. That is why we traditionally have had an online vs offline map. We can revisit. 

## App Settings
### Collection 
- Accuracy / Distance: 10 meters (this is only when they plan to use their GPS location, they can still drag the point)
- GPS Averaging: Enabled and optional, 5 Points to Average (could be useful on next building collapse or when Ground Control Points are needed).
- Streaming: Enabled and optional, in theory could be used to make tracklogs if something goes wrong with QuickCapture.
- Fix Type: Any
- Collecting new features: Center the map and add a point at your location (this reduces the number of clicks, especially with the location calculations).
- Manual location: Allow manual location
- Photo upload size: Medium
- Show related types: Disabled (not used, yet)
- Snapping: Enabled
- Delete all points: Disabled
### Feature Actions
- Collect here: Enabled
- Copy: Copy Attributes
### Layer Filters
- Segments: Mission Type, Completion Status, Team Name
- Tracklog: Mission Type, Team Name, Squad ID, Operator Name
- Worksites: Team Name, Squad ID, Operator Name, Follow-up Status, Worksite Triage Category, Probability of Viable Victim Rating, Structure Risk Rating
- Waypoints: Team Name, Squad ID, Operator Name, Mission Type, Waypoint, Waypoint Category, Follow-up Status, Assigned To
## Sharing
- Make sure shared into the NSARGC 3 Group

