Documentation for Strategic Dashboard.

## Downloading Data 
Widgets with three dots in the upper right corner have been configured to export data. 
In the widget's General tab, enable one or both options. Some widgets, like Indicators, only have source data as a download option, while other, like Charts, have both options available. 

<img width="227" height="68" alt="image" src="https://github.com/user-attachments/assets/5f2383c3-38bf-4a42-9c32-2bb592889df3" />

* Summarized data download - exports whatever subset of data appears in the widget
* Source data download - exports all data from the source layer or geodatabase

Once enabled, the menu to export data (three dots) appears in the widget's header. Data is then exported as a CSV.

<img width="478" height="218" alt="downloading source data" src="https://github.com/user-attachments/assets/a34692de-2244-47bd-98d6-0681821f78b4" />

## Reference Values
Indicator widgets can show more than one value. For example, Indicator this widget displays both the total number of submissions to a survey, along with a count of how many new submissions were added today. The regular computed value is on top, and the reference value is at the bottom in orange text. 

### Configuring a Reference Value in an Indicator Widget
Choose an indicator widget to add a reference value to. In the Data tab, expand the Reference section and select a source layer. It can be the same one that the main indicator is pulling from, or a different layer.
The options for configuring the reference value look exactly the same as in the regular settings: Filters, Statistic, and Field. 

In the widget's Indicator tab, you can arrange the position of the main value (calculated/value) and the reference value (calculated/reference). In the example image, the reference value is showing new survey submissions for today, so a + symbol and "Today" has been added along with orange text. 

### Workaround for Bug with Large Datasets
If the Indicator widget is drawing from a particularly large dataset, like the Waypoints feature layer, the reference value may not display accurately. A workaround can be achieved by splitting the Indicator with Reference Value into two separate widgets. In the Strategic Dashboard, each of the Indicators at the bottom are two separate widgets that appear to function as one.

<img width="488" height="222" alt="indicators" src="https://github.com/user-attachments/assets/4ce26855-765a-4f07-9578-197b55d2cff0" />

For example, the top widget contains the label "Confirmed Interactions" and the total number of interactions. The bottom widget contains the reference value: the count of confirmed interactions that took place today. 

<img width="305" height="158" alt="image" src="https://github.com/user-attachments/assets/e3e97c85-c410-4396-aed4-8924a59faf0f" />

Workflow: 
1. Create the primary indicator showing the main calculated value and give it a label. This label will serve for both top and bottom widget, as in the image above.
2. Create the secondary indicator, which will hold the reference value, and drag it below the first. 

<img width="174" height="254" alt="image" src="https://github.com/user-attachments/assets/8a5c58f2-58d5-4993-bdaa-8fa6bf4fcce6" />

3. In the second widget's Indicator tab, add any additional symbols, text, or color to give context to what the reference value is showing. 

<img width="305" height="194" alt="image" src="https://github.com/user-attachments/assets/f8e54ca1-7268-4336-9cfd-c99b972d4d68" />

## Filters and Filter Actions
The collapsible side panel labeled "Dashboard Controls" is a collection of Category Selectors, which act as filters for the widgets in the rest of the dashboard, and for one another. 

<img width="915" height="409" alt="dashboard controls" src="https://github.com/user-attachments/assets/1ef87807-9b6a-4ddc-a727-deec15baf137" />

Hover over any of the filters and go into Configure to set up interactions between filters and other widgets. The Actions tab shows the various ways that the Incident selector interacts with the other filter widgets. For example, when an Incident is selected, the Approval Status Selector is filtered down as well, showing only the statuses that pertain to the selected incident. Both the source and target fields are Incident Name, which means the field name is the same in both the source (Waypoints layer) and the target which is being filtered (Approval Status). 

<img width="222" height="254" alt="image" src="https://github.com/user-attachments/assets/43c43642-d25a-498d-a307-28ff5aebdaad" />

Setting up many Actions for one widget creates a cascade effect, where the options for the other selectors become more and more limited, showing only relevant options and reducing the need to scroll through many items. 











