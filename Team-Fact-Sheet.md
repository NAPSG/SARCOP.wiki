This is the documentation Wiki for SARCOP related to Team Fact Sheet and associated Power Automate / Make workflows.

WATCH these videos to get oriented with the workflows. https://go.screenpal.com/u/FcTw/TeamFactSheet

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/b5f65343-d788-4584-927f-0fbc83181b6e)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/98734594-0b07-4909-abc8-dfa610a5c068)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a289e4d7-3507-40d5-bd70-1a47a5f99fc3)

# Symbology 
The default symbology for Team Fact Sheet should be based on the resource definitions found in the Resource Typing Library (https://rtlt.preptoolkit.fema.gov/Public) and utilizing these symbols from the SARGeo Community
https://github.com/NAPSG/USR-Symbology/tree/main/Resource

![image](https://github.com/user-attachments/assets/ed87715f-1646-43cd-b757-ac686ca3acd9)

# Data Model
The data model for Team Fact Sheet is maintained in ArcGIS Online as a feature layer (06f0e9 SARCOP v9 Team Fact Sheet Feature Layer). The below is a snapshot of the fields. 

1 - 96 of 96
Schema updated: Jun 7, 2025, 8:51 AM


Display Name	Field Name	Type
	ObjectID	objectid	ObjectID
	GlobalID	globalid	GlobalID
	CreationDate	CreationDate	Date
	Creator	Creator	String
	EditDate	EditDate	Date
	Editor	Editor	String
	Incident Name	incident_name	String
	Team Status Report Time	team_status_report_time	Date
	Team Status	team_status	String
	Location Description	location_description	String
	Team Status Comments	team_status_comments	String
	Resource Type - OLD	resource_type	String
	Other - Resource Type	resource_other	String
	Type Level	tf_type	String
	Other - Type Level	tf_type_other	String
	Number of People Deployed	approximate_number_of_people_de	Double
	Primary Planning Point of Contact Name	point_of_contact_for_incident_m	String
	Primary Planning Role	primary_role	String
	Other - Primary Planning Role	primary_role_other	String
	Primary Planning E-mail	primary_e_mail	String
	Primary Planning Phone Number	primary_phone_number	String
	Secondary Planning Point of Contact Name	secondary_point_of_contact_name	String
	Secondary Planning Contact Role	secondary_contact_role	String
	Other - Secondary Planning Contact Role	secondary_contact_role_other	String
	Secondary Planning E-mail	secondary_e_mail	String
	Secondary Planning Phone Number	secondary_phone_number	String
	Access to SARCOP	access_to_sarcop	String
	Access to ArcGIS Online	access_to_arcgis_online	String
	Your ArcGIS Online Username	your_arcgis_online_username	String
	Additional Comments/Needs (Admin or GIS)	commentsneeds_admin_or_gis	String
	Agency Type	agency_type	String
	Latitude DD	latitude_dd	String
	Longitude DD	longitude_dd	String
	Notable Activites	notable_activites	String
	Do you have a Secondary Plans Point of Contact?	do_you_have_a_secondary_plans_p	String
	Do you have a Task Force Leader Point of Contact?	do_you_have_a_task_force_leader	String
	Task Force Leader 1 Name	task_force_leader_1_name	String
	Task Force Leader 1 E-mail	task_force_leader_1_e_mail	String
	Task Force Leader 1 Phone	task_force_leader_1_phone	String
	Do you have a SECOND Task Force Leader Point of Contact?	do_you_have_a_second_task_force	String
	Task Force Leader 2 Name	task_force_leader_2_name	String
	Task Force Leader 2 E-mail	task_force_leader_2_e_mail	String
	Task Force Leader 2 Phone	task_force_leader_2_phone	String
	Team Name	team_name	String
	Other - Team Name	team_nh_other	String
	Do you have a Logistics Team Leader Point of Contact?	do_you_have_a_logistics_team_le	String
	Logistics Team Leader Name	logistics_team_leader_name	String
	Logistics Team Leader E-mail	logistics_team_leader_e_mail	String
	Logistics Team Leader Phone	logistics_team_leader_phone	String
	Delete This?	delete_this	String
	Deployment or Training?	deployment_or_training	String
	City	city	String
	Zip	zip	String
	Resource Type	resource_type_names	String
	Team Alias	team_alias	String
	Do you have a Safety Officer Point of Contact?	do_you_have_a_safety_officer_po	String
	Safety Officer Name	safety_officer_name	String
	Safety Officer E-Mail	safety_officer_e_mail	String
	Safety Phone Number	safety_phone_number	String
	Transit Status	transit_status	String
	Current Destination	current_destination	String
	Estimated Time of Arrival	estimated_time_of_arrival	Date
	ETA Delay	eta_delay	String
	Other - Agency Type	_agency_type_other	String
	Peer Support	peer_support	String
	Peer Support Deployed	peer_support_deployed	Double
	Canine Deployment	canine_deployment	String
	Number of LF Canine Deployed	number_of_lf_canine_deployed	Double
	Number of HRD Canine Deployed	number_of_hrd_canine_deployed	Double
	FEMA Region	fema_region	String
	Activation Date and Time	activation_date_and_time	Date
	Departure Date and Time	departure_date_and_time	Date
	Time To Assemble (Days)	time_to_assemble_days	Double
	Time To Assemble (Hours)	time_to_assemble_hours	Double
	Number of Sponsoring Agency Personnel	number_of_sponsoring_agency_per	Double
	Number of Participating Agency Personnel	number_of_participating_agency	Double
	Number of Civilians	field_125	Double
	Number of Swiftwater Personnel	number_of_swiftwater_personnel	Double
	Number of Rigid Inflatable Boats	number_of_rigid_inflatable_boat	Double
	Number of Jon Boats	number_of_jon_boats	Double
	Number of Prime Mover Vehicles	number_of_prime_mover_vehicles	Double
	Number of Light Vehicles	number_of_light_vehicles	Double
	Point of Arrival Date and Time	point_of_arrival_date_and_time	Date
	Time to Arrival (Days)	time_to_arrival_days	Date
	Notable Activities (for Incident)	notable_activities_for_incident	String
	Assignments	assignments	String
	Challenges	challenges	String
	Key Training Activities	key_training_activities	String
	Positions Trained	positions_trained	String
	Training Hours Accrued	training_hours_accrued	Double
	AAR Collection meeting prior to DEMOB	aar_collection_meeting_prior_to	String
	Departure to Home Date and Time	departure_to_home_date_and_time	Date
	Arrival to Home Date and Time	arrival_to_home_date_and_time	Date
	Total Days Deployed	total_days_deployed	Double
	Task Force AAR	task_force_aar	String
	Photos And Files	Photos And Files	Attachment


# Team Fact Sheet Survey123
The Team Fact Sheet Survey was created in the Survey123 Web Designer - item: f0c2ab27da8f49e6bf98d28926b416a0
https://survey123.arcgis.com/surveys/f0c2ab27da8f49e6bf98d28926b416a0/design

IMPORTANT: When sharing a direct link to TFS, use the suffix ?isOrgSignIn=false so the end user is not prompted with the NAPSG log-in page. https://survey123.arcgis.com/share/f0c2ab27da8f49e6bf98d28926b416a0?isOrgSignIn=false

## Team Fact Sheet Design Notes
The Survey is setup in sections with additional questions for FEMA Task Forces. See note below about making changes to the Design!

## Feature Layers Settings
Whenever you make a change in Survey123 Web Designer - you *must* go to these feature layers and make this specific change to editing so that more than just the person who entered the Survey can make updates.
[9794a7 SARCOP v9 Team Fact Sheet Editable View (arcgis.com)](https://napsg.maps.arcgis.com/home/item.html?id=7f0fba474fc24e9dae655ba49a9794a7) - this one seems to repeatedly set itself back to only allowing editors to edit their own features. 
![image](https://github.com/user-attachments/assets/82782768-98eb-4e8a-ab52-09205cc4b1ab)

## Team Fact Sheet Webhooks
Microsoft Power Automate is a webhook service provided in the Microsoft Office 365 platform.
Doc: https://doc.arcgis.com/en/survey123/browser/create-surveys/webhooks.htm#ESRI_SECTION1_C52B77E37FAD462AB58F09982E381240

Be sure to check the settings for the Webhooks to make sure that they are set to both add and edit. 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/51bef02b-8c2e-439b-a0a0-fbf35f28fb20)

# Flow: Team Fact Sheet (Add/Edit) to Excel
Team Fact Sheet adds row to Excel when added or edited. We use this spreadsheet as a back-up and "log" of adds and edits since we only keep the last record in Survey123 for each form entered. 
Doc: https://www.esri.com/arcgis-blog/products/survey123/constituent-engagement/instantly-load-survey123-data-in-excel-with-microsoft-power-automate

## Basic Setup 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/833ec59f-ab5a-4790-b1bb-58eeb0a2f4b1)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/2dfe8985-67c7-42f8-907c-b58388488838)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/fe3a5a6f-e5db-4d40-a1cc-29575352a535)

## Output 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/c98d3f01-9d24-4b88-83df-b8b10d3cb1d3)


## Flow: Formatting Date from Survey123 to Excel
Be sure to format this as shown to convert to Eastern Time (Zulu -4, and don't forget to update for -5 when Daylights Savings changes...)

This .txt file is saved in the Projects / Team Fact Sheet folder
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/2a7bffec-7c51-4d19-893d-3f049fa77e7a)

# Flow: Team Fact Sheet (Add/Edit) to Teams / E-Mail
This flow will send a Teams notification and email every time a new entry is added or when an entry is edited. 


![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a53cd2c0-234d-4ff6-99f6-2f2b5ed752c8)

Survey123 Configuration 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/3e4635c2-bd84-4eee-ac09-053ee6afcc2e)

Send an E-mail Configuration
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/b8e05e04-b315-42a6-b104-44da1461f780)

HTML Format for e-mail can be copied and pasted from here https://github.com/pjdohertygis/SARCOP/blob/62be7e7eb1ef5020d08b6a237a2e91932f318ef0/Team%20Fact%20Sheet%20to%20Email%20HTML.html

# Flow: Team Fact Sheet Reminder E-mail
We are using Power Automate ArcGIS Premium Connector to create an Email List variable as json, grab the primary plans contact email where "Delete This = No", and send an email at set time each day.

Doc: https://www.esri.com/arcgis-blog/products/power-bi/announcements/arcgis-connectors-in-power-automate/

![image](https://github.com/user-attachments/assets/7fcba79d-63b4-4ce5-88ac-3418769ca598)
https://make.powerautomate.com/environments/Default-704f5648-5ff3-466f-8561-36dbea0440e6/flows/f2c3be91-4e2d-424b-aa06-ab3bfe158afe?backUrl=null

# Team Fact Sheet Dashboard
For awareness - I have created a Team Fact Sheet Dashboard - owned by nsargc_napsg
App https://www.arcgis.com/apps/dashboards/f1bdf94be2c94c8c96e0b8654c7fcd9a
Web Map [Team Fact Sheet Overview Web Map - Overview (arcgis.com)](https://napsg.maps.arcgis.com/home/item.html?id=489f5e3ab9044b24bc4325e4ad27257c)
 
This is an ArcGIS Dashboard for quickly filtering and accessing Team Fact Sheet information and downloading attachments. The primary audience is the US&R IST Resource Unit Leader but may be used by NRCC SAR Unit Leader and similar roles.
 
It defaults to only showing Deployed Teams and Delete This = No. 
You can turn those off from the sidebar.