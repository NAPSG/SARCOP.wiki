Documentation for QuickCapture for Wide Area Search.

# General Settings
![image](https://github.com/user-attachments/assets/87121383-5533-464e-ae01-f9f27da5f605)

* Background color: C0C2C4
* Horizontal accuracy: 6 meters
* Set required accuracy: disabled (this allows the user to get prompted if there is an accuracy issue, but does not prevent collection)
* Distance threshold 10 meters (this allows for enough detail to see where someone has been, but reducing the size of data. It can be adjusted for missions where more detail is needed). 
* Allow location edits: Enabled, 15 seconds
* Photo size: 640 px (reduce size of dataset, can be increased when needed)
* Coordinate notation format: MGRS

# Manage project layers
![image](https://github.com/user-attachments/assets/e392ffbd-b66a-498d-92d3-ae4477c05fa0)
* Update with Version 10, but should be Waypoints, Worksites, Logistics, and Tracklog
* Set default properties for all device variables and Project User Inputs - this will save you time in configuration later.

# Configure project map
![image](https://github.com/user-attachments/assets/e8336c25-d006-4146-a7c3-dc8095699709)
* Map should be the same as the one used in Field Maps (except when using a mobile map package for offline)
* Symbology for unsent data: Layer symbology
* Display on tablet: Show buttons and map side by side

# Project details
![image](https://github.com/user-attachments/assets/cb9f6971-c2cf-42d9-8a9c-833193795401)
* Thumbnail should reflect real-world deployment and v10 (ask Jared for thumbnail template)
* Data recovery email: nsargc@publicsafetygis.org
* Summary: This is a QuickCapture Project for Wide Area Search - hosted by the National SAR Geospatial Coordination Group. Updated to v10.
* Description: This is a QuickCapture Project for Wide Area Search - hosted by the National SAR Geospatial Coordination Group. This allows users in the field to quickly add waypoints (with limited details) and tracklogs, view a common operating map, and connect to other apps. Updated for v10.
* Terms of use: <p style='margin-top:0pt; margin-bottom:0pt; margin-left:0in; text-indent:0in; text-align:left; word-break:normal;'><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'>FEMA
Urban Search &amp; Rescue and ESF9 Partners Only.<span>  </span></span><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'>No
</span><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'><a href='https://www.dhs.gov/privacy-training/what-personally-identifiable-information' rel='nofollow ugc'>Sensitive
Personally Identifiable Information</a></span><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'>
is allowed. Please contact </span><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'><a href='mailto:fema-usr-gis@fema.dhs.gov' rel='nofollow ugc'>fema-usr-gis@fema.dhs.gov</a></span><span style='font-size:14.0pt; font-family:Calibri; color:#363637;'> if
you have questions or concerns.</span></p>

# Exclusive groups
![image](https://github.com/user-attachments/assets/25bb29c0-70ff-41d4-85b7-e56baa27133b)
* Make sure multiple tracklogs cannot collected simultaneously.
![image](https://github.com/user-attachments/assets/4444bfb2-54d3-405c-9d00-1a7232c97581)

# Project user inputs
## Team Name 
* NOTE: I believe we need to hack the json for this to work across multiple layers, see the json editor section.
* Label: Team Name (Search for it!)
* Input type: Choice list
* Apply hint: What is your team name? Start typing to search. If you do not see your Team in the list, select "Other". 
* Apply input mask: Disable
* This is a required user input: Enabled

## Squad ID
* Label: Squad ID
* Input type: Single line text
* Apply hint: What is your squad designation? Number Only (e.g. If Squad 1, enter "1")
* Apply input mask: Enabled D000
* This is a required user input: Enabled

## Your Name
* Label: Your Name
* Input type: Single line text
* Apply hint: Provide your name here.
* Apply input mask: Disabled
* This is a required user input: Enabled

# Button user inputs

# Webhooks

# Location sharing

# JSON editor

