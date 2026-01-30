## Editing
Users with appropriate permissions can add, update, or delete individual features directly within an ArcGIS Dashboard, without opening the layer in a separate web map or ArcGIS Pro.

This tool supports single-feature edits only and is not intended for bulk or complex editing workflows. Users must be signed in, have editing permissions, and editing must be enabled at both the feature layer and dashboard levels.

### Enabling Editing in the Feature Layer
1. Open the layer’s Settings tab.
2. Under Editing options, enable Editing. Optional settings include change tracking and sync.
3. Under Editing capabilities, enable Add, Delete, and/or Update. For Update, choose whether users can edit attributes only or both attributes and geometry. Attribute edits can be made directly in the Dashboard; geometry edits require editing the feature layer.

<img width="228" height="232" alt="image" src="https://github.com/user-attachments/assets/82497246-44bf-4f58-9146-4fc2e2ff2d54" />

4. Ensure "Editors can see all features" is enabled.
<img width="305" height="208" alt="image" src="https://github.com/user-attachments/assets/541e51db-3236-4e57-abad-e3e9c7de0a49" />
  
### Configuring the Edit Tool
Create a Table widget. In the Data tab, select a source layer, Waypoints. Choose Features under Table Type.
<img width="487" height="213" alt="image" src="https://github.com/user-attachments/assets/decaa250-1548-46bb-bfab-f45de55b9e6d" />
In the General tab, give the widget a meaningful name. This keeps the dashboard organized and helps make configuring actions like filtering easier. 
Enable “Allow attribute updating”. 
<img width="487" height="215" alt="image" src="https://github.com/user-attachments/assets/43c2bda5-ab99-4e27-8c58-3df957056708" />

The result is a feature-based table with the edit option appearing within the list of waypoints.

## Filters
The Dashboard Controls panel contains Category Selectors, a type of widget that acts as a filter. These filters can be configuring to interact with one another; for example, selecting an Incident can automatically filter available values in other selectors like Branch, Division, and Approval Status. Filter actions are set up via the widget's Actions tab. Configuring actions for each filter creates a cascade effect, narrowing down choices and improving relevance as users interact with the dashboard.

### Filter Actions
In the images below, the Incident Selector (the first filter within the Dashboard Controls panel) is configured to interact with the Approval Status Selector. The source field and target field are both "Incident Name", meaning that this field exists and is named identically in both datasets.

<img width="952" height="431" alt="image" src="https://github.com/user-attachments/assets/9ea67f23-6662-4b23-9028-2c61658c739a" />

<img width="222" height="254" alt="image" src="https://github.com/user-attachments/assets/7ae5328f-aa2c-4c98-811f-14535c6db21f" />


