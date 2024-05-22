This is the documentation Wiki for SARCOP related to Team Fact Sheet and associated Power Automate / Make workflows.

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/b5f65343-d788-4584-927f-0fbc83181b6e)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/98734594-0b07-4909-abc8-dfa610a5c068)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a289e4d7-3507-40d5-bd70-1a47a5f99fc3)


# Team Fact Sheet Survey123
The Team Fact Sheet Survey was created in the Survey123 Web Designer - item: f0c2ab27da8f49e6bf98d28926b416a0
https://survey123.arcgis.com/surveys/f0c2ab27da8f49e6bf98d28926b416a0/design

IMPORTANT: When sharing a direct link to TFS, use the suffix ?isOrgSignIn=false so the end user is not prompted with the NAPSG log-in page. https://survey123.arcgis.com/share/f0c2ab27da8f49e6bf98d28926b416a0?isOrgSignIn=false

## Team Fact Sheet Design
The Survey is setup in sections with additional questions for FEMA Task Forces. See note below about making changes to the Design!

## Feature Layers Settings
Whenever you make a change in Survey123 Web Designer - you *must* go to these feature layers and make this specific change to editing so that more than just the person who entered the Survey can make updates.
[9794a7 SARCOP v9 Team Fact Sheet Editable View (arcgis.com)](https://napsg.maps.arcgis.com/home/item.html?id=7f0fba474fc24e9dae655ba49a9794a7) - this one seems to repeatedly set itself back to only allowing editors to edit their own features. 
[5aa796 SARCOP v9 Team Fact Sheet Fieldworker View (arcgis.com)](https://napsg.maps.arcgis.com/home/item.html?id=0c62b522aa834d54bf23f1eb365aa796)

## Team Fact Sheet Webhooks
Be sure to check the settings for the Webhooks to make sure that they are set to both add and edit. 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/51bef02b-8c2e-439b-a0a0-fbf35f28fb20)

# Flow: Team Fact Sheet (Add/Edit) to Excel
Team Fact Sheet adds row to Excel when added or edited. We use this spreadsheet as a back-up and "log" of adds and edits since we only keep the last record in Survey123 for each form entered. 

## Basic Setup 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/833ec59f-ab5a-4790-b1bb-58eeb0a2f4b1)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/2dfe8985-67c7-42f8-907c-b58388488838)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/fe3a5a6f-e5db-4d40-a1cc-29575352a535)

## Output 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/c98d3f01-9d24-4b88-83df-b8b10d3cb1d3)


## Flow: Formatting Date from Survey123 to Excel
Be sure to format this as shown to convert to Eastern Time (Zulu -4)

formatDateTime(
    addHours(
        addSeconds('1970-01-01', div(int(triggerBody()?['feature']?['attributes']?['team_status_report_time']), 1000)),
        -4
    ),
    'MM/dd/yyyy HH:mm'
)


# Flow: Team Fact Sheet (Add/Edit) to Teams / E-Mail
This flow will send a Teams notification and email every time a new entry is added or when an entry is edited. 

![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/a53cd2c0-234d-4ff6-99f6-2f2b5ed752c8)

Survey123 Configuration 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/3e4635c2-bd84-4eee-ac09-053ee6afcc2e)

Send an E-mail Configuration
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/b8e05e04-b315-42a6-b104-44da1461f780)

HTML 

<!DOCTYPE html>
<html>
<head>
    <style>
        body {
            font-family: Arial, sans-serif;
            font-size: 14px;
        }
        .section {
            margin-bottom: 15px;
        }
        .bold {
            font-weight: bold;
        }
        .underline {
            text-decoration: underline;
        }
        /* Adjust the width of the content */
        .content {
            max-width: 500px; /* Adjust the value as needed */
        }
        /* Ensure resource type text doesn't get cut off */
        .resource-type {
            word-wrap: break-word;
        }
    </style>
</head>
<body>
    <div class="section">
        <p>
            Hello @{triggerOutputs()?['body/feature/attributes/point_of_contact_for_incident_m']},
        </p>
        <p>
            Thank you for submitting your @{triggerOutputs()?['body/feature/attributes/deployment_or_training']} Team Fact Sheet (@{triggerOutputs()?['body/eventType']}) for @{triggerOutputs()?['body/feature/attributes/team_name']}. 
        </p>
    </div>
    <div class="section">
        <p>
            <b>Resource:</b> @{triggerOutputs()?['body/feature/attributes/resource_type_names']}
            <br>
           <b>People:</b> @{triggerOutputs()?['body/feature/attributes/approximate_number_of_people_de']} people
            <br>
            <b>Type:</b> @{triggerOutputs()?['body/feature/attributes/tf_type']}
            <br>
            <b>Status:</b> @{triggerOutputs()?['body/feature/attributes/team_status']}
            <br>
            <b>Location:</b> @{triggerOutputs()?['body/feature/attributes/location_description']}
            <br>
            <b>City &amp; Zip:</b> @{triggerOutputs()?['body/feature/attributes/city']}, @{triggerOutputs()?['body/feature/attributes/zip']}
            <br>
            <b>Notable Activities:</b> @{triggerOutputs()?['body/feature/attributes/notable_activites']}
            <br>
            <b>Report Time:</b> @{formatDateTime(
    addHours(
        addSeconds('1970-01-01', div(int(triggerBody()?['feature']?['attributes']?['team_status_report_time']), 1000)),
        -4
    ),
    'MM/dd/yyyy HH:mm'
)} Eastern (Zulu -4)
            <br>
        </p>
    </div>
    <div class="section">
        <p>
           <b>Updating Your Team Fact Sheet:</b>
            <br>
            To update your status, access the existing Team Fact Sheet survey through this unique link: <a href="https://survey123.arcgis.com/share/f0c2ab27da8f49e6bf98d28926b416a0?mode=edit&amp;globalId=@{triggerOutputs()?['body/feature/result/globalId']}&amp;isOrgSignIn=false">Edit Survey</a>.
        </p>
    </div>
    <div class="section">
        <p>
           <b>Important Note:</b>
            <br>
            If the link doesn't work, copy and paste it into your browser's address bar. If prompted to sign in to an organization-specific page, choose "not a member of this organization" and use your username (@{triggerOutputs()?['body/userInfo/username']}) and password. <a href="https://napsg.maps.arcgis.com/sharing/rest/content/items/cddf3583774e48fc94b4c2009b830a5a/data">See job-aid</a>
        </p>
    </div>
</body>
</html>

## Note: Formatting Date from Survey123 to Email
Be sure to format this as shown to convert to Eastern Time (Zulu -4)

formatDateTime(
    addHours(
        addSeconds('1970-01-01', div(int(triggerBody()?['feature']?['attributes']?['team_status_report_time']), 1000)),
        -4
    ),
    'MM/dd/yyyy HH:mm'
)
# Flow: Team Fact Sheet Reminder E-mail
More details coming soon.

# Team Fact Sheet Dashboard
For awareness - I have created a Team Fact Sheet Dashboard - owned by nsargc_napsg
App https://www.arcgis.com/apps/dashboards/f1bdf94be2c94c8c96e0b8654c7fcd9a
Web Map [Team Fact Sheet Overview Web Map - Overview (arcgis.com)](https://napsg.maps.arcgis.com/home/item.html?id=489f5e3ab9044b24bc4325e4ad27257c)
 
This is an ArcGIS Dashboard for quickly filtering and accessing Team Fact Sheet information and downloading attachments. The primary audience is the US&R IST Resource Unit Leader but may be used by NRCC SAR Unit Leader and similar roles.
 
It defaults to only showing Deployed Teams and Delete This = No. 
You can turn those off from the sidebar.