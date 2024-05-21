This is the documentation Wiki for SARCOP Related Power Automate / Make workflows.

# Team Fact Sheet (Add/Edit) to Excel
Team Fact Sheet adds row to Excel when added or edited. We use this spreadsheet as a back-up and "log" of adds and edits since we only keep the last record in Survey123 for each form entered. 

## Basic Setup 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/833ec59f-ab5a-4790-b1bb-58eeb0a2f4b1)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/2dfe8985-67c7-42f8-907c-b58388488838)
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/fe3a5a6f-e5db-4d40-a1cc-29575352a535)

## Output 
![image](https://github.com/pjdohertygis/SARCOP/assets/4256979/c98d3f01-9d24-4b88-83df-b8b10d3cb1d3)


## Note: Formatting Date from Survey123 to Excel
Be sure to format this as shown to convert to Eastern Time (Zulu -4)

formatDateTime(
    addHours(
        addSeconds('1970-01-01', div(int(triggerBody()?['feature']?['attributes']?['team_status_report_time']), 1000)),
        -4
    ),
    'MM/dd/yyyy HH:mm'
)


# Team Fact Sheet (Add/Edit) to E-Mail

## Note: Formatting Date from Survey123 to Email
Be sure to format this as shown to convert to Eastern Time (Zulu -4)

formatDateTime(
    addHours(
        addSeconds('1970-01-01', div(int(triggerBody()?['feature']?['attributes']?['team_status_report_time']), 1000)),
        -4
    ),
    'MM/dd/yyyy HH:mm'
)
# Team Fact Sheet Reminder E-mail