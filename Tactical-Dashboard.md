## Editing
Users with appropriate permissions can add, update, or delete individual features directly within an ArcGIS Dashboard, without opening the layer in a separate web map or ArcGIS Pro.

This tool supports single-feature edits only and is not intended for bulk or complex editing workflows. Users must be signed in, have editing permissions, and editing must be enabled at both the feature layer and dashboard levels.

### Enabling Editing in the Feature Layer
1. Open the layer’s Settings tab.
2. Under Editing options, enable Editing. Optional settings include change tracking and sync.
3. Under Editing capabilities, enable Add, Delete, and/or Update. For Update, choose whether users can edit attributes only or both attributes and geometry. Attribute edits can be made directly in the Dashboard; geometry edits require editing the feature layer.
<img width="455" height="464" alt="image" src="https://github.com/user-attachments/assets/82497246-44bf-4f58-9146-4fc2e2ff2d54" />
4. Ensure "Editors can see all features" is enabled.
<img width="610" height="416" alt="image" src="https://github.com/user-attachments/assets/541e51db-3236-4e57-abad-e3e9c7de0a49" />
  
### Configuring the Edit Tool
Create a Table widget. In the Data tab, select a source layer, Waypoints. Choose Features under Table Type.
<img width="975" height="426" alt="image" src="https://github.com/user-attachments/assets/decaa250-1548-46bb-bfab-f45de55b9e6d" />
In the General tab, give the widget a meaningful name. This keeps the dashboard organized and helps make configuring actions like filtering easier. 
Enable “Allow attribute updating”. 
<img width="975" height="430" alt="image" src="https://github.com/user-attachments/assets/43c2bda5-ab99-4e27-8c58-3df957056708" />

The result is a feature-based table with the edit option appearing within the list of waypoints.