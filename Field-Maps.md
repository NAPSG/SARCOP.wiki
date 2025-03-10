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

