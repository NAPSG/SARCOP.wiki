## Editing
Users with appropriate permissions can add, update, or delete individual features directly within an ArcGIS Dashboard, without opening the layer in a separate web map or ArcGIS Pro.

This tool supports single-feature edits only and is not intended for bulk or complex editing workflows. Users must be signed in, have editing permissions, and editing must be enabled at both the feature layer and dashboard levels.

### Enabling Editing in the Feature Layer
1. Open the layer’s Settings tab.
2. Under Editing options, enable Editing. Optional settings include change tracking and sync.
3. Under Editing capabilities, enable Add, Delete, and/or Update. For Update, choose whether users can edit attributes only or both attributes and geometry. Attribute edits can be made directly in the Dashboard; geometry edits require editing the feature layer.
4. Ensure "Editors can see all features" is enabled.

### Enabling Editing in the Dashboard
1. In the Map widget, select Configure.
2. Under Layer actions, enable Allow attribute updating.
  
### Configuring an Edit Table Tool
Edits can be made by accessing either the Edit option in a feature’s pop-up, or within a Table widget, which simplifies the editing process by displaying a list of features. 

Create an Edit Widget. In the Data tab, select a source layer, Waypoints. Choose Features under Table Type. The value field is “Waypoint” because that is the name of the particular feature which will be displayed in the widget as you can see on the right. 
 
In the General tab, give the widget a meaningful name. This keeps the dashboard organized and helps make configuring actions like filtering easier. 
Enable “Allow attribute updating”. 
 
The result is a feature-based table with the edit option appearing within the list of waypoints.