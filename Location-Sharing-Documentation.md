# Troubleshooting
Here is a checklist we use to onboard new agencies to Location Sharing. For more information see Esri Documentation https://doc.arcgis.com/en/arcgis-online/administer/configure-location-tracking.htm

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a42ab407-d60a-4337-8f0f-98546a727e1f)

# Group
Here is the ArcGIS Online Group we use to aggregate location sharing. 
https://www.arcgis.com/home/group.html?id=8e95e3c576304ab49f5fc8396f41484b#overview

# Symbol
Our current best practices for Location Sharing symbology. We use this basic symbol. Choose the Public Safety category, then change to list view, search for law enforcement. Size = 20. Dark blue is reserved for NSARGC / FEMA. Teal is used for all other agencies. We will revisit this approach in the Winter 2024.
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/7694e109-41b9-4e11-bc37-27eaabe2c0b4)

# Symbol Transparency
To show the "age" of the last update at a glance, we have implemented this approach
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a96dd7e0-12c0-467f-b2ad-87e0e9c2f3ba)

with the expression 

var time = Round(DateDiff(Now(),$feature["location_timestamp"], 'hours'),0)
var threshold = When(time <=12,100, time>=12,0,0)
return threshold

# Labels
We use two scale dependent labels to provide details based on your zoom level.
## Zoomed Out
Label field 
= $feature["full_name"]

Label filter 

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/ca4a383b-2d46-4bcb-b9ac-a27ce015a43a)

Label style 
Arial Regular Size 13
Color 696969
Halo d3d3d3

Visible range - Counties to Cities

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/44bb5410-9be4-4e1c-89ed-08292d6622e3)

## Zoomed In
Label field
var Name = Left($feature.category, 16)
var FullName = $feature["full_name"]
var Username = $feature["created_user"];
var hours = Round(DateDiff(Now(),$feature["location_timestamp"], 'hours'),0)
var minutes = Round(DateDiff(Now(),$feature["location_timestamp"], 'minutes'),0)
var days = Round(DateDiff(Now(),$feature["location_timestamp"], 'days'),0)
var TimeSince = IIF(minutes == 0, "Last seen just now",IIF(hours<=1, "Last seen "+minutes+" Minutes ago", IIF(hours>24, "Last seen "+days+" days ago", "Last Seen " + hours + " hours ago")))

return Name + TextFormatting.NewLine + FullName + TextFormatting.NewLine + TimeSince

Label filter

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/8c324425-fadb-4708-982a-8a84a4c9308f)

Label style
Arial Regular Size 13
Color 696969
Halo d3d3d3

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/f9b1e215-46ea-47d0-b6f6-fe0d6e558a65)

Visible range = Cities to Room

# Velocity (Future)
We will use this space to document aggregating location sharing layers into SARCOP. 