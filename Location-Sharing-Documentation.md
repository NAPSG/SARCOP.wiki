# Troubleshooting
Here is a checklist we use to onboard new agencies to Location Sharing. For more information see Esri Documentation https://doc.arcgis.com/en/arcgis-online/administer/configure-location-tracking.htm

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a42ab407-d60a-4337-8f0f-98546a727e1f)

# Group
Here is the ArcGIS Online Group we use to aggregate location sharing. 
https://www.arcgis.com/home/group.html?id=8e95e3c576304ab49f5fc8396f41484b#overview

# Symbol
Our current best practices for Location Sharing symbology. 
We use this basic symbol "head" symbol. 
Choose the Public Safety category, then change to list view, search for law enforcement. 
Size = 20. 
Dark blue is reserved for NSARGC / FEMA. 
Teal is used for all other agencies. 
We will revisit this approach in the Winter 2024.
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/7694e109-41b9-4e11-bc37-27eaabe2c0b4)

# Symbol Transparency
To show the "age" of the last update at a glance, we have implemented this approach

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a96dd7e0-12c0-467f-b2ad-87e0e9c2f3ba)

with the expression 

var time = Round(DateDiff(Now(),$feature["location_timestamp"], 'hours'),0)
var threshold = When(time <=12,100, time>=12,0,0)
return threshold

# Filter
To enforce "drop off" after users have not been active, use the filter below so they disappear after 12 hours.

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/70466b86-a8a0-4f2c-bbb4-c57260204100)


# Labels
We use two scale dependent labels to provide details based on your zoom level.
## Zoomed Out
Label Field
= $feature["full_name"]

Label Filter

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

# Pop-ups
In general, we accept the default pop-up symbology.

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/6f0136f5-86b7-44da-a391-3ea5ef494e78)


Title - {full_name}<br />{last_edited_date} 

Location Sharing Graphics Expression

    var N = 'N';
    var NE ='NE';
    var E = 'E';
    var SE = 'SE';
    var S = 'S';
    var SW = 'SW';
    var W = 'W';
    var NW = 'NW';
    var speedUnits = 'mph';
    var accuracyUnits = 'm';
    var battery_percentage = $feature["battery_percentage"]/100
    var speed = round($feature.speed/0.44704, 1)
    var course = $feature.course
    var activity = $feature.activity
    var horizontal_accuracy = $feature["horizontal_accuracy"]
    //find the right icon for battery
    var batteryChoices = [
    '<svg width="32" height="32"><path d="M10 30h12a2.006 2.006 0 0 0 2-2V6a2.006 2.006 0 0 0-2-2h-2V3a1.003 1.003 0 0 0-1-1h-6a1.003 1.003 0 0 0-1 1v1h-2a2.006 2.006 0 0 0-2 2v22a2.006 2.006 0 0 0 2 2zM9 6a1 1 0 0 1 1-1h3V3h6v2h3a1 1 0 0 1 1 1v22a1 1 0 0 1-1 1H10a1 1 0 0 1-1-1zm12 21H11v-4h10z"></path></svg>',
    '<svg width="32" height="32"><path d="M10 30h12a2.006 2.006 0 0 0 2-2V6a2.006 2.006 0 0 0-2-2h-2V3a1.003 1.003 0 0 0-1-1h-6a1.003 1.003 0 0 0-1 1v1h-2a2.006 2.006 0 0 0-2 2v22a2.006 2.006 0 0 0 2 2zM9 6a1 1 0 0 1 1-1h3V3h6v2h3a1 1 0 0 1 1 1v22a1 1 0 0 1-1 1H10a1 1 0 0 1-1-1zm12 22H11v-4h10zm0-5H11v-4h10z"></path></svg>',
    '<svg width="32" height="32"><path d="M10 30h12a2.006 2.006 0 0 0 2-2V6a2.006 2.006 0 0 0-2-2h-2V3a1.003 1.003 0 0 0-1-1h-6a1.003 1.003 0 0 0-1 1v1h-2a2.006 2.006 0 0 0-2 2v22a2.006 2.006 0 0 0 2 2zM9 6a1 1 0 0 1 1-1h3V3h6v2h3a1 1 0 0 1 1 1v22a1 1 0 0 1-1 1H10a1 1 0 0 1-1-1zm12 21H11v-4h10zm0-5H11v-4h10zm0-5H11v-4h10z"></path></svg>',
    '<svg width="32" height="32"><path d="M10 30h12a2.006 2.006 0 0 0 2-2V6a2.006 2.006 0 0 0-2-2h-2V3a1.003 1.003 0 0 0-1-1h-6a1.003 1.003 0 0 0-1 1v1h-2a2.006 2.006 0 0 0-2 2v22a2.006 2.006 0 0 0 2 2zM9 6a1 1 0 0 1 1-1h3V3h6v2h3a1 1 0 0 1 1 1v22a1 1 0 0 1-1 1H10a1 1 0 0 1-1-1zm12 21H11v-4h10zm0-5H11v-4h10zm0-5H11v-4h10zm0-5H11V8h10z"></path></svg>']
    var findBatterySVG = When(battery_percentage <= 0.25 , batteryChoices[0], battery_percentage <= 0.50 , batteryChoices[1], battery_percentage <= 0.75 , batteryChoices[2], battery_percentage <= 1 , batteryChoices[3],batteryChoices[3])
    //find the right icon for activity
    var activityChoices = [
    '<svg width="32" height="32"><path d="M17 21h-1c0-2.959 1.227-3.919 2.371-5.207.916-1.031 1.639-1.846 1.629-3.264C20 10.104 18.08 9 16.167 9 14.16 9 12 10.194 12 12.817h-1a4.523 4.523 0 0 1 1.648-3.628A5.549 5.549 0 0 1 16.168 8C18.637 8 21 9.555 21 12.525a5.598 5.598 0 0 1-1.881 3.932C18.043 17.668 17 18.421 17 21zm.5 3.5a1 1 0 1 0-1 1 1.002 1.002 0 0 0 1-1zm12.3-8A13.3 13.3 0 1 1 16.5 3.2a13.3 13.3 0 0 1 13.3 13.3zm-1 0a12.3 12.3 0 1 0-12.3 12.3 12.314 12.314 0 0 0 12.3-12.3z"></path></svg>',
    '<svg width="32" height="32"><path d="M14 4.5A2.5 2.5 0 1 1 16.5 7 2.499 2.499 0 0 1 14 4.5zM18.646 8h-4.293a2.75 2.75 0 0 0-2.668 2.085l-1.97 7.902a.88.88 0 0 0 .186.755 1.134 1.134 0 0 0 .864.428.94.94 0 0 0 .855-.587L13.512 12v6l-.907 10.917A1 1 0 0 0 13.602 30h.087a1 1 0 0 0 .98-.804l1.83-10.179 1.83 10.178a1 1 0 0 0 .981.805h.087a1 1 0 0 0 .997-1.083L19.487 18v-6l1.892 6.583a.94.94 0 0 0 .855.587 1.134 1.134 0 0 0 .864-.428.88.88 0 0 0 .185-.755l-1.969-7.902A2.75 2.75 0 0 0 18.646 8z"></path></svg>',
    '<svg width="32" height="32"><path d="M23.263 28.594a1.218 1.218 0 0 1 .039.258 1.392 1.392 0 0 1-2.664.636l-2.206-6.219-4.442-5.304-.331-5.553-2.693 4.761a.946.946 0 0 1-1.322.339.923.923 0 0 1-.34-1.206c.826-1.617 2.79-5.425 4-7.473 2.021.167 4.268.374 4.354 2.021l.375 6.917 3.105 4.323s2.087 6.356 2.125 6.5zm-12.36.641l4.13-5.485.45-2.131-2.015-2.407-.955 3.002L8.59 27.7a1.391 1.391 0 1 0 2.313 1.535zm8.027-17.094l.134 2.47 3.672 2.595a1.128 1.128 0 0 0 1.054-1.931zM15.5 3A2.5 2.5 0 1 0 18 5.5 2.5 2.5 0 0 0 15.5 3z"></path></svg>',
    '<svg width="32" height="32"><path d="M18.5 8A2.5 2.5 0 1 1 21 5.499 2.5 2.5 0 0 1 18.5 8zM9.073 9.87l.739 5.318c0 .906 2.062.624 2.03-.063l-.5-3.469 3.365-.614-1.277 6.297 4.61 5.349-1.88 5.713a1.215 1.215 0 0 0 .5 1.656c.668.251 1.422-.078 1.901-1.182.06-.136 2.438-6.563 2.438-6.563l-3.607-4.14 1.382-6.789c.332-1.615-1.79-2.382-3.704-3.053zm.166 16.352l3.409-.935 2.602-3.998-1.446-1.678-2.157 3.387-3.363.82a1.298 1.298 0 0 0-1 1.537 1.863 1.863 0 0 0 1.955.867zm12.903-13.42l-2.588.765-.479 2.35 3.755-1.025a1.128 1.128 0 0 0-.688-2.09z"></path></svg>',
    '<svg width="32" height="32"><path d="M16 5.5A2.5 2.5 0 1 1 18.5 8 2.498 2.498 0 0 1 16 5.5zm-1.042 19.02a1.545 1.545 0 0 0 1.021 1.688c.73.104 1.23-.25 1.452-1.211.034-.145 1.173-6.518 1.173-6.518l-3.979-2.146 2.823-4.087L19.498 15H24a1 1 0 0 0 0-2h-3.498l-2.434-3.27a1.63 1.63 0 0 0-.48-.551.995.995 0 0 0-.11-.083l-1.107-.765a1.685 1.685 0 0 0-2.194.595l-4.09 6.534a1 1 0 0 0 .367 1.408l5.114 2.8zM29.8 24.5a5.3 5.3 0 1 1-5.3-5.3 5.3 5.3 0 0 1 5.3 5.3zm-1.8 0a3.5 3.5 0 1 0-3.5 3.5 3.504 3.504 0 0 0 3.5-3.5zm-15.2 0a5.3 5.3 0 1 1-5.3-5.3 5.3 5.3 0 0 1 5.3 5.3zm-1.8 0A3.5 3.5 0 1 0 7.5 28a3.504 3.504 0 0 0 3.5-3.5z"></path></svg>',
    '<svg width="32" height="32"><path d="M13 21h6a2.002 2.002 0 0 0 2-2v-1H11v1a2.002 2.002 0 0 0 2 2zm7-2a1.001 1.001 0 0 1-1 1h-6a1.001 1.001 0 0 1-1-1zm3.496-10.7a2.42 2.42 0 0 0-2.15-1.3H10.654a2.42 2.42 0 0 0-2.152 1.302L6.702 12H3v1.075a1.924 1.924 0 0 0 1.878 1.92A3.152 3.152 0 0 0 4 17.161v9.127a.713.713 0 0 0 .712.712h2.576A.713.713 0 0 0 8 26.288v-1.565l.046.005C10.147 24.93 12.972 25 16 25c3.682 0 6.23-.082 8-.267v1.555a.713.713 0 0 0 .712.712h2.576a.713.713 0 0 0 .712-.712v-9.127a3.152 3.152 0 0 0-.878-2.166A1.924 1.924 0 0 0 29 13.075V12h-3.702zm-14.094.44A1.422 1.422 0 0 1 10.655 8h10.69a1.42 1.42 0 0 1 1.253.74l2.526 5.186-.154.074H7.04l-.161-.077zM4 13.074V13h2.215l-.487 1h-.804A.926.926 0 0 1 4 13.075zM7 26H5v-1.777a11.7 11.7 0 0 0 2 .388zm20 0h-2v-1.388a11.194 11.194 0 0 0 2-.43zm1-13v.075a.926.926 0 0 1-.924.925h-.804l-.487-1zm-2.092 2.287a2.137 2.137 0 0 1 .337.227A2.165 2.165 0 0 1 27 17.159L24 18l-3 3h4a2.955 2.955 0 0 0 2-1.307v3.416c-1.428.79-6.765.922-11 .941-3.035-.022-9.537-.116-11-.896v-3.461A2.955 2.955 0 0 0 7 21h4l-3-3-3-.84a2.077 2.077 0 0 1 1.096-1.875L6.591 15h18.845zm.633 3.04A2.196 2.196 0 0 1 24.937 20h-1.523l1.108-1.107zm-21.082 0l2.02.566L8.585 20H7.063a2.196 2.196 0 0 1-1.604-1.674z"></path></svg>']
    var findActivitySVG = When(activity == 0 , activityChoices[0], activity==1 , activityChoices[1], activity==2 , activityChoices[2], activity ==3 , activityChoices[3], activity==4 , activityChoices[4],activity==5 , activityChoices[5],activityChoices[0])
    //find the right icon for course
    var courseChoices = [
    '<svg width="32" height="32"><path d="M16 5.5l-8 18 8-4 8 4zm0 13a1 1 0 0 0-.447.105l-5.507 2.754L 16 7.962l5.954 13.397-5.507-2.754A1 1 0 0 0 16 18.5zm0-16.3A13.8 13.8 0 1 0 29.8 16 13.815 13.815 0 0 0 16 2.2zm0 26.6A12.8 12.8 0 1 1 28.8 16 12.815 12.815 0 0 1 16 28.8z"></path></svg>', 
    '<svg width="32" height="32"><path d="M 23.424471,8.576523 5.0396944,15.64759 13.524975,18.476017 16.353403,26.9613 Z m -9.192389,9.192388 A 1,1 0 0 0 13.84176,17.527082 L 8.0003503,15.580415 21.683573,10.31742 16.420578,24.000643 14.473913,18.159234 A 1,1 0 0 0 14.232082,17.768911 Z M 25.757923,6.2430707 a 13.8,13.8 0 1 0 0,19.5161473 13.815,13.815 0 0 0 0,-19.5161473 z M 6.948882,25.052112 a 12.8,12.8 45 1 1 18.101934,-1e-6 12.815,12.815 0 0 1 -18.101934,1e-6 z"></path></svg>',
    '<svg width="32" height="32"><path d="M 26.499086,16.000703 8.4990852,8.0007018 12.499085,16.000701 8.499084,24.000703 Z m -13.000002,-1e-6 a 1,1 0 0 0 -0.105,-0.446999 l -2.753999,-5.507001 13.396999,5.954 -13.397,5.954 2.754001,-5.507 a 1,1 0 0 0 0.105,-0.447 z m 16.3,1e-6 a 13.8,13.8 0 1 0 -13.8,13.799999 13.815,13.815 0 0 0 13.8,-13.799999 z m -26.6000007,0 A 12.8,12.8 45 1 1 15.999084,28.800702 12.815,12.815 0 0 1 3.1990833,16.000703 Z"></path></svg>',
    '<svg width="32" height="32"><path d="M 23.422562,23.425174 16.351495,5.0403971 13.523067,13.525678 5.037784,16.354106 Z m -9.192389,-9.19239 a 1,1 0 0 0 0.241829,-0.390321 L 16.418669,8.001053 21.681664,21.684275 7.9984408,16.42128 13.839851,14.474615 a 1,1 0 0 0 0.390322,-0.241831 z m 11.52584,11.525842 a 13.8,13.8 0 1 0 -19.5161467,-1e-6 13.815,13.815 0 0 0 19.5161467,1e-6 z M 6.9469719,6.9495847 a 12.8,12.8 45 1 1 8e-7,18.1019333 12.815,12.815 0 0 1 -8e-7,-18.1019333 z"></path></svg>',
    '<svg width="32" height="32"><path d="m 15.995994,26.500297 8,-18.0000002 -8,3.9999982 -8.0000019,-3.9999993 z m 0,-13.000002 a 1,1 0 0 0 0.446998,-0.105 l 5.507002,-2.753999 -5.954,13.396998 -5.954001,-13.396998 5.507001,2.754 a 1,1 0 0 0 0.447,0.104999 z m -10e-7,16.3 a 13.8,13.8 0 1 0 -13.7999996,-13.8 13.815,13.815 0 0 0 13.7999996,13.8 z m 0,-26.6000006 A 12.8,12.8 45 1 1 3.1959936,16.000294 12.815,12.815 0 0 1 15.995993,3.2002944 Z"></path></svg>',
    '<svg width="32" height="32"><path d="M 8.5715218,23.423773 26.956298,16.352707 18.471018,13.524278 15.642589,5.0389954 Z m 9.1923892,-9.192388 a 1,1 0 0 0 0.390322,0.241829 l 5.841409,1.946667 -13.683221,5.262995 5.262994,-13.6832225 1.946665,5.8414095 a 1,1 0 0 0 0.241831,0.390322 z M 6.23807,25.757224 a 13.8,13.8 0 1 0 4e-7,-19.5161469 13.815,13.815 0 0 0 -4e-7,19.5161469 z M 25.047111,6.9481835 a 12.8,12.8 45 1 1 -18.1019329,-2e-7 12.815,12.815 0 0 1 18.1019329,2e-7 z"></path></svg>',
    '<svg width="32" height="32"><path d="m 5.4978724,15.996672 17.9999996,8.000003 -3.999999,-8.000001 4,-8.0000026 z m 13.0000006,2e-6 a 1,1 0 0 0 0.105001,0.446997 l 2.753999,5.507001 -13.3969987,-5.953998 13.3969967,-5.954001 -2.753999,5.507 a 1,1 0 0 0 -0.104999,0.447001 z m -16.2999995,-2e-6 A 13.8,13.8 0 1 0 15.997873,2.1966726 13.815,13.815 0 0 0 2.1978735,15.996672 Z m 26.6000005,0 a 12.8,12.8 45 1 1 -12.8,-12.7999992 12.815,12.815 0 0 1 12.8,12.7999992 z"></path></svg>',
    '<svg width="32" height="32"><path d="m 8.5762272,8.5715209 7.0710658,18.3847781 2.828428,-8.48528 8.485284,-2.828431 z m 9.1923868,9.1923911 a 1,1 0 0 0 -0.241828,0.39032 l -1.946666,5.84141 -5.262996,-13.683221 13.683222,5.262992 -5.841409,1.946666 a 1,1 0 0 0 -0.390323,0.241833 z M 6.2427759,6.2380692 a 13.8,13.8 0 1 0 19.5161461,-4e-7 13.815,13.815 0 0 0 -19.5161461,4e-7 z M 25.051817,25.04711 a 12.8,12.8 45 1 1 -1e-6,-18.101933 12.815,12.815 0 0 1 1e-6,18.101933 z"></path></svg>']
    var courseChoiceTexts = [N,NE,E,SE,S,SW,W,NW]
    var findCourseSVG = When(course <=22.5 || course > 337.5 , courseChoices[0], course <= 67.5 , courseChoices[1], course <= 112.5 , courseChoices[2], course <= 157.5 , courseChoices[3], course <= 202.5 , courseChoices[4], course <= 247.5, courseChoices[5],course <=292.5 , courseChoices[6],course <= 337.5 , courseChoices[7],courseChoices[0])
    var findCourseText = When(course <= 22.5 || course > 337.5 , courseChoiceTexts[0], course <= 67.5 , courseChoiceTexts[1], course <= 112.5 , courseChoiceTexts[2], course <= 157.5 , courseChoiceTexts[3], course <= 202.5 , courseChoiceTexts[4], course <= 247.5 , courseChoiceTexts[5],course <= 292.5 , courseChoiceTexts[6],course <= 337.5 , courseChoiceTexts[7],courseChoiceTexts[0])
    //find the right icon for accuracy
    var hAccuracyChoices = [
    '<svg width="32" height="32"><path d="M23.5 15.793L22.207 14.5l3-3L20.5 6.793l-3 3L16.207 8.5l1-1L10.5.793 7.793 3.5l6.707 6.707 1-1 1.293 1.293-3 3 4.707 4.707 3-3 1.293 1.293-1 1 6.707 6.707 2.707-2.707-6.707-6.707zM9.207 3.5L10.5 2.207 15.793 7.5 14.5 8.793zm6 10L20.5 8.207l3.293 3.293-5.293 5.293zM28.5 22.793L23.207 17.5l1.293-1.293 5.293 5.293z"></path></svg>',
    '<svg width="32" height="32"><path d="M23.5 15.793L22.207 14.5l3-3L20.5 6.793l-3 3L16.207 8.5l1-1L10.5.793 7.793 3.5l6.707 6.707 1-1 1.293 1.293-3 3 4.707 4.707 3-3 1.293 1.293-1 1 6.707 6.707 2.707-2.707-6.707-6.707zM9.207 3.5L10.5 2.207 15.793 7.5 14.5 8.793zm6 10L20.5 8.207l3.293 3.293-5.293 5.293zM28.5 22.793L23.207 17.5l1.293-1.293 5.293 5.293zm-16.716-2.577A6.07 6.07 0 0 0 16.007 22l-.014 1A7.093 7.093 0 0 1 9 16.007l1-.014a6.07 6.07 0 0 0 1.784 4.223z"></path></svg>',
    '<svg width="32" height="32"><path d="M23.5 15.793L22.207 14.5l3-3L20.5 6.793l-3 3L16.207 8.5l1-1L10.5.793 7.793 3.5l6.707 6.707 1-1 1.293 1.293-3 3 4.707 4.707 3-3 1.293 1.293-1 1 6.707 6.707 2.707-2.707-6.707-6.707zM9.207 3.5L10.5 2.207 15.793 7.5 14.5 8.793zm6 10L20.5 8.207l3.293 3.293-5.293 5.293zM28.5 22.793L23.207 17.5l1.293-1.293 5.293 5.293zM15.993 23A7.093 7.093 0 0 1 9 16.007l1-.014A6.092 6.092 0 0 0 16.007 22zM5 16h1a10.011 10.011 0 0 0 10 10v1A11.012 11.012 0 0 1 5 16z"></path></svg>',
    '<svg width="32" height="32"><path d="M23.5 15.793L22.207 14.5l3-3L20.5 6.793l-3 3L16.207 8.5l1-1L10.5.793 7.793 3.5l6.707 6.707 1-1 1.293 1.293-3 3 4.707 4.707 3-3 1.293 1.293-1 1 6.707 6.707 2.707-2.707-6.707-6.707zM9.207 3.5L10.5 2.207 15.793 7.5 14.5 8.793zm6 10L20.5 8.207l3.293 3.293-5.293 5.293zM28.5 22.793L23.207 17.5l1.293-1.293 5.293 5.293zM15.993 23A7.093 7.093 0 0 1 9 16.007l1-.014A6.092 6.092 0 0 0 16.007 22zM5 16h1a10.011 10.011 0 0 0 10 10v1A11.012 11.012 0 0 1 5 16zm-4 0h1a14.016 14.016 0 0 0 14 14v1A15.017 15.017 0 0 1 1 16z"></path></svg>']
    var findHAccuracySVG = When(horizontal_accuracy <= 25 , hAccuracyChoices[3], horizontal_accuracy <=50 , hAccuracyChoices[2], horizontal_accuracy <=100 , hAccuracyChoices[1], horizontal_accuracy <=500 , hAccuracyChoices[0],hAccuracyChoices[0])
    var battery_percentage_string = Text(battery_percentage, "#%");
    if (isEmpty(speed)) { speed = 0 };
    var speed_string = Text(speed, "#.# " + speedUnits);
    var horizontal_accuracy_string = Text(horizontal_accuracy, "#.# " + accuracyUnits);
    var popupHTML = `<div style="display:inline-block; width:100%; text-align:center;">
        <div style="display:inline-block;width:32;padding:10px;">
            ${findBatterySVG}<p style="text-align: center;">${battery_percentage_string}</p>
        </div>
        <div style="display:inline-block;width:32;padding:10px;">
            ${findActivitySVG}<p style="text-align: center;">${speed_string}</p>
        </div>
        <div style="display:inline-block;width:32;padding:10px;">
            ${findCourseSVG}<p style="text-align: center;">${findCourseText}</p>
        </div>
        <div style="display:inline-block;width:32;padding:10px;">
            ${findHAccuracySVG}<p style="text-align: center;">${horizontal_accuracy_string}</p>
        </div>
    </div>`
    return {
      type:'text',
      text:popupHTML
    }

**Coordinates Expression**

  function metersToLatLon(mx, my) {

   var originShift = 2.0 * PI * 6378137.0 / 2.0;

   var lon = (mx / originShift) * 180.0;

   var lat = (my / originShift) * 180.0;

   lat = 180.0 / PI * (2.0 * Atan(Exp(lat * PI / 180.0)) - PI / 2.0);

return [lat, lon];

}


var poly = Geometry($feature);

var result = '';

if (!IsEmpty(poly)) {

   var latlon = metersToLatLon(poly.x, poly.y);

   result = Round(latlon[0], 6) + ', ' + Round(latlon[1], 6);

}

return result;


# Velocity (Future)
We will use this space to document aggregating location sharing layers into SARCOP. 