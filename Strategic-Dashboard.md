## Downloading Data 
Widgets with a three-dots menu in the upper right corner have been configured to export data. 
In the widget's General tab, enable one or both options, depending on what is available for that type of widget. 
* Summarized data download exports whatever subset of data appears in the widget
* Source data download exports all data from the source layer or geodatabase
Data exports generate CSV files. 

<img width="478" height="218" alt="downloading source data" src="https://github.com/user-attachments/assets/a34692de-2244-47bd-98d6-0681821f78b4" />
<img width="227" height="68" alt="image" src="https://github.com/user-attachments/assets/5f2383c3-38bf-4a42-9c32-2bb592889df3" />

## Reference Values
Indicator widgets can display both total and reference values (e.g. "Waypoints" vs. "+1 Today"). The total/main value appears at the top, while the reference value appears below. Reference values can illustrate trends like changes over time. 

### Creating a Reference Value 
In the indicator's Data tab, expand the Reference section. Select a source layer (it can be the same one that the main indicator is pulling from, or a different layer) and configure it using the filters, statistic and field options. 

The reference value can be styled to differentiate it from the main calculated value. Change the text size, color, position, and add any extra information (like "Today") in the Indicator tab. 

### Workaround for Bug with Large Datasets
When an Indicator widget pulls from a particularly large dataset, the reference value may not render correctly. A workaround can be achieved by splitting the indicator into two separate widgets.

In the Strategic Dashboard, each of the indicators at the bottom are two separate widgets that appear as one.

<img width="488" height="222" alt="indicators" src="https://github.com/user-attachments/assets/4ce26855-765a-4f07-9578-197b55d2cff0" />

<img width="305" height="158" alt="image" src="https://github.com/user-attachments/assets/e3e97c85-c410-4396-aed4-8924a59faf0f" />

Workflow: 
1. Create a primary indicator for the main value. Give it a title/label, which will serve for both top and bottom widgets.
2. Create a secondary indicator for the refence value and position it below the first. Add any additional aspects to give context to the second value. 

<img width="174" height="254" alt="image" src="https://github.com/user-attachments/assets/8a5c58f2-58d5-4993-bdaa-8fa6bf4fcce6" />

<img width="305" height="194" alt="image" src="https://github.com/user-attachments/assets/f8e54ca1-7268-4336-9cfd-c99b972d4d68" />

## Filters
The Dashboard Controls panel contains Category Selectors, a type of widget that acts as a filter. These filters can be configuring to interact with one another; for example, selecting an Incident can automatically filter available values in other selectors like Branch, Division, and Approval Status. Filter actions are set up via the widget's Actions tab. Configuring actions for each filter creates a cascade effect, narrowing down choices and improving relevance as users interact with the dashboard.  

### Configuring Filter Actions
In the images below, the Incident Selector (the first filter within the Dashboard Controls panel) is configured to interact with the Approval Status Selector. The source field and target field are both "Incident Name", meaning that this field exists and is named identically in both datasets. 

<img width="915" height="409" alt="dashboard controls" src="https://github.com/user-attachments/assets/1ef87807-9b6a-4ddc-a727-deec15baf137" />

<img width="222" height="254" alt="image" src="https://github.com/user-attachments/assets/43c43642-d25a-498d-a307-28ff5aebdaad" />












