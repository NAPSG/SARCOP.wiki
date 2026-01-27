Documentation for Strategic Dashboard.

## Downloading Data 
Most widgets can be configured to export data. 
In the widget's General tab, enable one or both options: 
* Summarized data download - exports whatever subset of data appears in the widget
* Source data download - exports all data from the source layer or geodatabase
Once enabled, a menu (three dots) appears in the widget header. Data is exported as a CSV.

## Reference Values

Indicator widgets can show more than one value. For example, Indicator this widget displays both the total number of submissions to a survey, along with a count of how many new submissions were added today. The regular computed value is on top, and the reference value is at the bottom in orange text. 

### Configuring a Reference Value in an Indicator Widget
Choose an indicator widget to add a reference value to. In the Data tab, expand the Reference section and select a source layer. It can be the same one that the main indicator is pulling from, or a different layer.
 
The options for configuring the reference value look exactly the same as in the regular settings: Filters, Statistic, and Field. 

In the widget's Indicator tab, you can arrange the position of the main value (calculated/value) and the reference value (calculated/reference). In the example image, the reference value is showing new survey submissions for today, so a + symbol and "Today" has been added along with orange text. 

### Workaround for Bug with Large Datasets
If the Indicator widget is drawing from a particularly large dataset, like the Waypoints feature layer, the reference value may not display accurately. A workaround can be achieved by splitting the Indicator with Reference Value into two separate widgets. 

In the Strategic Dashboard, each of the three Indicators at the bottom are actually two widgets that appear as one. 

1. Create the primary indicator showing the main calculated value and give it a label. This label will serve for both top and bottom widget.
2. Create the secondary indicator, which will hold the reference value, and drag it below the first. 
3. In the Indicator tab, add any additional symbols, text, or color to give context to what the reference value is showing. 








