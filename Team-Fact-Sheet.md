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
The data model for Team Fact Sheet is maintained in ArcGIS Online as a feature layer (06f0e9 SARCOP v9 Team Fact Sheet Feature Layer). The below is a snapshot of the fields. You can explore the core data model with the most important fields in this Public View: [797dc7 SARCOP v9 Team Fact Sheet Public Stakeholder View](https://www.arcgis.com/home/item.html?id=16839ecd52a8479bbb2d0b14fa797dc7&view=list&sortOrder=desc&sortField=defaultFSOrder#data)

The Resource Types are derived from this Table: [Urban Search and Rescue RTLT Table](https://www.arcgis.com/home/item.html?id=cee151e5ceea4dc6a63b2dc5fd5e7412) 
![image](https://github.com/user-attachments/assets/75f4f99e-7d1a-46e8-856a-ee90f20207f5)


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

Be sure to check the settings for the Webhooks to make sure that they are set to both add and edit. The webhooks highlighted below are the most recent, and capture the 3 new PowerAutomate flows: Recurring Email Reminder + TFS Emails and Create Features (NAPSG), and Bulk Export (Response System).  Because the Bulk Export flow connects to various Response System M365 apps, it must remain in that M365 org and cannot be recreated in the NAPSG M365 org at this time.
<img width="799" height="562" alt="image" src="https://github.com/user-attachments/assets/91667457-d849-4eae-9fec-d6759e93812a" />

# Flow: Team Fact Sheet (Add/Edit) to Excel
### _(!) Note: this workflow is still live, but will be deprecated in favor of the new PowerAutomate flows that create features into an Activity Log feature layer and is available in the TFS Dashboards.  Feedback from future incidents this season and from the ISTs will determine when to kill the Excel workflow._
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

# Flow: TFS Sends Emails and Creates Changelog
This flow sends the Team an initial email with a summary of their TFS and a unique link to update, as well as a close-out email when their TFS is marked Delete This = Yes.  Every new or edited TFS creates an individual feature in an Activity Log layer that's added as a table to the TFS Dashboards.

## Flow
<img width="2199" height="796" alt="image" src="https://github.com/user-attachments/assets/d0ffcd00-54d7-48cb-8aa7-2abf8f1e481b" />

## Activity Log Feature Layer
[TFS Activity Log Feature Layer (NAPSG)](https://services.arcgis.com/0ZRg6WRC7mxSLyKX/arcgis/rest/services/Team_Fact_Sheet_Changelog_History/FeatureServer)

<img width="2931" height="1822" alt="image" src="https://github.com/user-attachments/assets/97878124-c693-402a-a889-f5eac217c713" />

# Flow: Team Fact Sheet Recurring E-mail Reminder (NAPSG M365)
Utilizes a Recurrence action and Power Automate ArcGIS Premium Connector to query for TFS' marked Delete This = No, then for each event/TFS record, it further queries by Deployment or Training and sends the appropriate email at 1900 EST daily.  Once a Team marks their TFS as Delete This = Yes they fall out of this recurring email loop.
<img width="1473" height="1039" alt="image" src="https://github.com/user-attachments/assets/f16642bd-7dff-49f1-838d-f89a1513a105" />

Doc: https://www.esri.com/arcgis-blog/products/power-bi/announcements/arcgis-connectors-in-power-automate/

# Team Fact Sheet Dashboards
The Sandbox and Deployment TFS Dashboards are identical and filtered for Training and Deployment TFS, respectively.  They require log-ins.  They now also contain an activity log from the new PowerAutomate flow that creates a feature for every edit of an existing TFS.
[Sandbox TFS Dashboard](https://www.arcgis.com/apps/dashboards/8ab8a8a454434eada43e40a2a6d67801)
[Deployment TFS Dashboard](https://www.arcgis.com/apps/dashboards/f1bdf94be2c94c8c96e0b8654c7fcd9a)
[TFS Dashboard Web Map](https://napsg.maps.arcgis.com/home/item.html?id=489f5e3ab9044b24bc4325e4ad27257c)

<img width="3829" height="1930" alt="image" src="https://github.com/user-attachments/assets/9c62b84e-1279-46da-9626-1ae28ec9e9c6" />
 
Users can quickly filter for information and receive at glance metrics as well as download source data.  The primary audience is the US&R IST Resource Unit Leader but may be used by NRCC SAR Unit Leader and similar state and local roles.
 
