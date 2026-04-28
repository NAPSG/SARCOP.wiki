# Overview
This visualization library serves to capture layer configurations related to visibility range, transparency, effects, aggregation, pop-ups, field display names, and labeling.  It is not exhaustive, but instead serves to capture the finer differences in visual language between layers.  This is NOT a symbology hosting library with files (yet). If a particular visualization feature is missing, such as aggregation, it is assumed to be off / disabled and not relevant to the respective layer.

This resource begins with SARCOP v10 and is a living document.  Configurations captured here exist at the v10 Master IFS level, and allows for mid-incident / incident-specific changes to a view layer to be reverted back to the Master IFS post-incident.

POC for this library is Orlando Viera, NAPSG, oviera@publicsafetygis.org.

### [SARCOP Incident Feature Service v10 Master - a7625a](https://sargeo.maps.arcgis.com/home/item.html?id=b716d036201b458c8d61f25bbba7625a)
Pages nested in this Visualizations Library Wiki refer to this layer as the "Master" or as "v10".  This layer, along with all other v10 assets, lives in the [SARGeo ArcGIS Online Organization](https://sargeo.maps.arcgis.com/home/index.html)

# Waypoints - Clusters View
In v10, the **Waypoints - Clusters View** is deprecated in favor of using aggregation directly in the **Waypoints** layer.  See the **Waypoints** section for aggregation configuration.

# Waypoints
Symbology not captured here (yet).

## Pertinent Properties
![image](https://github.com/user-attachments/assets/6825b536-58e8-4fac-bb8b-3fd4ca1fd6bc)
![image](https://github.com/user-attachments/assets/b7437a70-3fe4-4bcf-bf2d-21f45dbc40e4)

## Aggregation
![image](https://github.com/user-attachments/assets/2f725fa0-eccc-4c1c-8c5a-8dc3dc89812f)

![image](https://github.com/user-attachments/assets/acaf8af5-47c2-4fb4-834e-bcecd260bce3)

![image](https://github.com/user-attachments/assets/04bc3ee1-5370-4189-92e8-abf20e63bb14)

![image](https://github.com/user-attachments/assets/60e24fa8-4608-4c0c-8534-ecffbc7824ae)

![image](https://github.com/user-attachments/assets/7046a89b-e10f-49c3-88d0-bb3ce3c6cf40)

![image](https://github.com/user-attachments/assets/67e45419-e2a3-4130-bb66-b9e4f87756b1)

![image](https://github.com/user-attachments/assets/66dcf11b-d7e8-4491-a1e4-66f359cc8ce7)

## Pop-Ups
![image](https://github.com/user-attachments/assets/19ee2430-addd-4594-ae0d-57158ed74941)

### Titles

**Titles** for ALL pop-ups will contain the layer name and relevant field in the singular, i.e., Incident Area: {event_name}, Logistics Point: {feature_category}, etc.

![image](https://github.com/user-attachments/assets/98b65b7c-31ab-4031-9951-199ccd251a2e)

### Attachments

![image](https://github.com/user-attachments/assets/c9845ca6-905c-4094-b96b-81e8db375188)

### Summary Text Box

Every pop-up has a text box titled **Summary** with the 4-7 most critical items listed as field call-backs.  (!) NOTE: to match the title string field for the Fields Lists that follow, "Summary" is font size 21px and set by editing the source code.

1) Open the Text content box

![image](https://github.com/user-attachments/assets/7c925616-b093-4506-a5c7-0857f63f600e)

2) Highlight "Summary" and set a font size; pick any

![image](https://github.com/user-attachments/assets/de8dd32c-fe1d-4dbd-a876-1d0d2ed92982)

3) Open the source code and change the font size you selected to 21px

![image](https://github.com/user-attachments/assets/9ceedace-d64b-4adb-861d-8a6fc21eb54e)

4) Click "Source" again to return to the text box

![image](https://github.com/user-attachments/assets/a331b6d9-90ed-404b-9bc5-dd2c28339417)

All pop-ups generally follow the same rich text styling.  Refer to each layer's text box screenshot and source code for proper configuration.

For **Waypoints**, here's the source code for pop-ups from v9 (field names may differ):

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `<span><strong>{start_time}</strong></span><strong> </strong><span>at <strong>{MGRS}&nbsp;</strong></span><br>`
    `<br>`
    `By <span><strong>{team_user}</strong> from <strong>Squad</strong> <strong>{squad_id} ({team_name})</strong></span><br>`
    `<br>`
    `Comments: <span><strong>{general_comments}&nbsp;</strong></span><br>`
    `<br>`
    `Follow-Up Status: <span><strong>{followup_status}</strong></span>`
`</p>`

### Field Lists

The Waypoints layer pop-up contains 4 different Fields lists and are categorized; reference each respective Field list's title.

![image](https://github.com/user-attachments/assets/981c11c1-cf62-4c32-b760-43d6f41d7bdf)

![WaypointInfoFieldList](https://github.com/user-attachments/assets/27df7ae4-88af-4982-a4b3-05971a827ef1)

![image](https://github.com/user-attachments/assets/be677541-294f-4362-97c2-1019c5b71467)

![image](https://github.com/user-attachments/assets/5db9b005-07f2-47ec-bf86-a68aff5be3fd)

(!) NOTE: some field display names have been modified for a better user experience.  As of 03/04/2025, reference the pop-up screenshots here and the field display name configuration in SARCOP v9 Sandbox Internal Map and the v10 Master for the latest reference.  

Examples include changing OBJECTID to ObjectID, DeleteThis to Send to Recycle Bin?, CreationDate to Time Uploaded to SARCOP, and many others.  

### Labels
Disabled

![image](https://github.com/user-attachments/assets/e3b738f8-0f5b-476f-af29-8c0baf74bda0)

### Pop-Up Sample

![image](https://github.com/user-attachments/assets/52a04933-e636-4e2b-a5bd-648ed3c07fdd)

# Logistics Points

Logistics Points are symbolize by Feature Category. The existing Logistics Points vectors are small, and you may need to bump the px up to 24px to achieve proper visualization.

![image](https://github.com/user-attachments/assets/adc8f5dd-c0bd-4ca2-a74f-b25ccf7413d7)

![image](https://github.com/user-attachments/assets/8fc3bc62-a890-446d-8905-fe66b6a57333)

## Pertinent Properties

![image](https://github.com/user-attachments/assets/cb45533c-9920-4a34-ade0-b99afec20bef)

## Pop-Ups

![image](https://github.com/user-attachments/assets/f425f677-8fa8-44ec-b9be-ad8b7dd0031d)

### Title

![image](https://github.com/user-attachments/assets/06107595-450f-4ac9-9022-65592ec603f8)

### Attachments

![image](https://github.com/user-attachments/assets/c7287635-5b4d-4c9b-9e3e-faaf8e371709)

### Summary Text Box

![image](https://github.com/user-attachments/assets/aef2910d-4f0b-421d-a8e4-bc6038f4268a)

### Field Lists

![image](https://github.com/user-attachments/assets/a6a4f6ab-9bf4-4df4-a97d-4fab9b3d5299)

### Labels

![image](https://github.com/user-attachments/assets/8039e89d-b64c-4867-8819-4cb819c88e7f)

![image](https://github.com/user-attachments/assets/60439ec6-ac87-4fa9-b994-c747cc15323e)
### Pop-Up Sample

![image](https://github.com/user-attachments/assets/b2cf38d0-89ef-41d5-8770-cc4a86d99b43)

# Tracklogs

Symbology not listed here (yet).

## Pertinent Properties

Transparency for **Tracklogs** is set to 25%.  The purpose of this is to not block basemap street labels and other centerline data, as Tracklogs by nature follow paths of ingress / egress and established roads can get congested with Tracklog line data.  In highly congested incidents, such as the Lahaina Fire, it may be necessary to increase transparency so as not to occlude areas with congested point data.  

![image](https://github.com/user-attachments/assets/bfd32122-a511-47bb-98ae-48651dc9a5cd)

## Pop-Ups

![image](https://github.com/user-attachments/assets/859e6a92-f739-447c-9ef5-1be63de1a01b)

### Title

![image](https://github.com/user-attachments/assets/2ffe8b7d-2a06-426a-a857-2167c48be31e)

### Attachments

![image](https://github.com/user-attachments/assets/3d64a688-3368-4cf0-8eaa-f0eca1e69add)

### Summary Text Box

![image](https://github.com/user-attachments/assets/9f96faae-030b-442c-8a40-a9350c20d4de)

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `<span><strong>{mission_type}</strong></span> by <span><strong>{team_user}</strong></span> from <strong>Squad </strong><span><strong>{team_squad}</strong></span><strong> (</strong><span><strong>{team_name}</strong></span><strong>)</strong><br>`
    `<br>`
    `Started on <span><strong>{start_time}</strong></span><br>`
    `Ended on <span><strong>{end_time}</strong></span><br>`
    `<br>`
    `Distance covered: <span><strong>{expression/expression0}</strong></span><strong>&nbsp;</strong><br>`
    `<br>`
    `Comments: <span><strong>{team_comments}</strong></span><strong>&nbsp;</strong>`
`</p>`

An expression is used in the Summary text box to convert the shape length field into miles:

![image](https://github.com/user-attachments/assets/4c79e59a-2fe7-4107-a24a-16e1b1ea3e00)

![image](https://github.com/user-attachments/assets/a2e06d12-e5f9-4bb2-b300-861f882f3172)

`Var distance = Length($feature, 'miles')`
`return round(distance,2) + " miles"`

### Field Lists

![image](https://github.com/user-attachments/assets/68d38ded-c9dc-4e94-9f32-7285dd73ccbf)

![image](https://github.com/user-attachments/assets/5f2d8182-e0af-4f51-bfaf-7fa884e3bb2f)

# Incident Area

## Pertinent Properties

![image](https://github.com/user-attachments/assets/49cbec1b-c594-41b5-a028-e928d85cce82)

## Symbology

![image](https://github.com/user-attachments/assets/f25b7d88-3969-460e-996c-0760fff97d74)

![image](https://github.com/user-attachments/assets/ed08819a-daab-42fd-91c2-8ece0982d942)

Select the second line style option:

![image](https://github.com/user-attachments/assets/d30c441a-d6cd-4a74-91e8-cef34e06586a)

## Pop-Ups

(!) Pop-Ups are disabled in the Internal Map to avoid UX confusion in the Tactical and Strategic Dashboards.

![image](https://github.com/user-attachments/assets/b2b3df4e-a849-49cd-9eb9-c4d82d5cf5b6)

### Title

![image](https://github.com/user-attachments/assets/19ae2af1-d149-4f14-81cf-5a13ae74b083)

### Summary Text Box

![image](https://github.com/user-attachments/assets/598f6b18-0766-45df-b951-517f534dad37)

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `Incident type: <span><strong>{event_type}</strong></span> started on <span><strong>{start_date}</strong></span><br>`
    `<br>`
    `Status: <span><strong>{Status}</strong></span><br>`
    `<br>`
    `Comments: <span><strong>{comments}</strong></span>`
`</p>`

### Field Lists

![image](https://github.com/user-attachments/assets/6fd51129-3d31-4a09-bf58-0dea76aa49ad)

### Labels

![image](https://github.com/user-attachments/assets/de1ab8d1-d163-4980-bc58-5c308c7439ac)

![image](https://github.com/user-attachments/assets/a7ba0c47-f0c0-40b9-878e-83e2c79354c6)

### Pop-Up Sample

![image](https://github.com/user-attachments/assets/378307bd-31c2-4e65-81c8-1e453a98bc31)

# Branches

## Pertinent Properties

![image](https://github.com/user-attachments/assets/0ba3b492-88bc-4edd-9efc-39750405088f)

## Symbology

![image](https://github.com/user-attachments/assets/9fd75bea-4bab-449f-b43a-cf1b16f06f72)

## Pop-Ups

(!) Pop-Ups are disabled in the Internal Map to avoid UX confusion in the Tactical and Strategic Dashboards.

![image](https://github.com/user-attachments/assets/885e8471-bcd2-4625-8e75-e1f7c824ae8c)

### Title

![image](https://github.com/user-attachments/assets/89dd8043-e5fe-491b-9938-29b53d8a56ac)

### Summary Text Box

![image](https://github.com/user-attachments/assets/f6f0d95d-c86a-40c4-892f-b016b4ff6788)

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `Branch: <span><strong>{branch}</strong></span><strong>&nbsp;</strong><br>`
    `<br>`
    `Status: <span><strong>{Status}&nbsp;</strong></span><br>`
    `<br>`
    `<span>Incident: <strong>{event_name}&nbsp;</strong></span>`
`</p>`

### Field Lists

![image](https://github.com/user-attachments/assets/8d896a97-9768-493d-8e50-c0d2adc0e1a4)

### Pop-Up Sample

![image](https://github.com/user-attachments/assets/9aee3940-0134-458e-8324-f41534a3179e)

# Divisions

## Pertinent Properties

![image](https://github.com/user-attachments/assets/fc6e151e-2277-416c-afa2-b1b380feae02)

## Symbology

Divisions are symbolized by the status attribute.

![image](https://github.com/user-attachments/assets/62c3cb2a-6f4b-4da5-9b25-f35c67ee8829)

### Complete

![image](https://github.com/user-attachments/assets/b4c92103-7897-4542-a89a-df2e7c96cb9d)

Fill

![image](https://github.com/user-attachments/assets/e55c9ef4-dd17-4b88-8ee2-108799391da5)

Outline

![image](https://github.com/user-attachments/assets/81367118-88a8-4f61-b5cc-68301692b8a9)

### Active

![image](https://github.com/user-attachments/assets/7a1781f3-ce55-47a6-af35-f45f058ed636)

![image](https://github.com/user-attachments/assets/9b8d04bd-d397-4ea0-b42e-cc4afb62ef15)

### Not Active

![image](https://github.com/user-attachments/assets/f6deb8fc-9798-4bd2-a1ec-45c013635197)

![image](https://github.com/user-attachments/assets/ca63f100-a4ad-4a29-b424-0e590a338dc2)

### Transparency by Attribute

The **Division** layer makes use of a transparency-by-attribute Arcade script.  The purpose of the script is to adjust fill transparency for **Complete** Divisions at 80000:1, 40000:1, and fully transparent at 20000:1, which is also the same scale that Search Segments become visible.

![image](https://github.com/user-attachments/assets/791edcc6-daf4-4a0d-b6d2-2a104d202bf1)

`var scale = $view.scale;`

`var transparency = When(`
    `scale >= 80000, 70,  // 70% transparency at or more zoomed out than 1:80,000`
    `scale >= 40000, 85,  // 85% transparency between 1:40,000 and 1:80,000`
    `100                  // 100% transparency (fully invisible) at more zoomed in than 1:40,000`
`);`

`return transparency;`

It is critical to adjust the sliders to the following values:

![image](https://github.com/user-attachments/assets/d68bbc0b-e29c-45f2-9fea-abfbd6efe020)

The transparency-by-attribute script and sliders are subject to change after v10 launch.

## Pop-Ups

(!) Pop-Ups are disabled in the Internal Map to avoid UX confusion in the Tactical and Strategic Dashboards.

![image](https://github.com/user-attachments/assets/4f7872e8-ee03-4d73-bc45-27cc645d2080)

### Title

![image](https://github.com/user-attachments/assets/6b72b059-3401-4f22-8686-b1c6cd3bd678)

### Summary Text Box

![image](https://github.com/user-attachments/assets/16d85698-5eaa-449c-9d3c-ccae61ee5755)

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `Division: <span><strong>{division}</strong></span><strong>&nbsp;</strong><br>`
    `<br>`
    `Status: <span><strong>{Status}</strong></span><strong>&nbsp;</strong><br>`
    `<br>`
    `Resources Assigned: <span><strong>{resources_assigned}</strong></span><strong>&nbsp;</strong><br>`
    `<br>`
    `Branch / Incident: <span><strong>{branch}</strong></span><strong>&nbsp;/ </strong><span><strong>{event_name}</strong></span><strong>&nbsp;</strong>`
`</p>`

### Field Lists

![image](https://github.com/user-attachments/assets/db481a73-f3fe-49ce-8b21-a1885edde4d2)

### Labels

![image](https://github.com/user-attachments/assets/fd35b368-85a2-4129-9f00-f9e73f1b9f04)

![image](https://github.com/user-attachments/assets/c980dcc0-ed07-44f0-affb-2092cb2c0c1b)

![image](https://github.com/user-attachments/assets/c2b7d3a6-7187-4c09-84a2-40bf4fc8870d)

![image](https://github.com/user-attachments/assets/83236cae-8502-4543-81df-75928557be0c)

![image](https://github.com/user-attachments/assets/308324fc-9fe2-4d18-94b8-1bb3e417f141)

![image](https://github.com/user-attachments/assets/d11b1ae2-907c-4fb5-b00a-d435ddee0a81)

### Pop-Up Sample

![image](https://github.com/user-attachments/assets/97fa512e-d421-4805-8d38-4b56974a3dba)

# Search Segments

## Symbology

Not captured here (yet).

## Pertinent Properties

![image](https://github.com/user-attachments/assets/44e9029a-5f9b-467d-aa24-3609bf39f45d)

## Pop-Ups

![image](https://github.com/user-attachments/assets/6b4aca6e-94fb-4708-bf31-3ebe18d39d7b)

### Attribute Expressions

Search Segments use several Arcade scripts to intersect a variety of information

![image](https://github.com/user-attachments/assets/f9c6959a-1c27-473b-a8f8-d4bbf2647080)


Estimated Buildings

![image](https://github.com/user-attachments/assets/e6130e80-a652-432d-b53f-914339f69469)

`var itemID = 'bb69f10baf334d4c935a0fb23d758f38'`
`var prtl = Portal("https://www.arcgis.com")`
`var buildings = FeatureSetByPortalItem(prtl,itemID, 0)`

`var countBuildings = Count(Intersects(buildings,$feature))`

`return countBuildings`


Total Waypoints in Segment

![image](https://github.com/user-attachments/assets/ef665888-b789-4dc2-a9b7-544002d9ecfd)

`// Write a script that returns a value that will be used to draw features.`
`// get the count for all buildings in an assignment area`
`var ItemID = '5f67f852d0f043799d7509efdaa16ad2'`
`var prtl = Portal("https://www.arcgis.com")`
`var waypoints = FeatureSetByPortalItem(prtl,itemID, 1)`

`var countWaypoints = Count(Intersects(waypoints,$feature))`

`return countWaypoints`


Area (Acres)

![image](https://github.com/user-attachments/assets/8a8c96c5-e963-41d5-88dc-7453e6ca552d)

`var SegArea = AreaGeodetic($feature, 'acres')`
`var roundedSegArea = Round(SegArea,2)`
`return roundedSegArea`


Building Density per Acre

![image](https://github.com/user-attachments/assets/9c9fd704-96fa-4017-a202-d2dc3a3d6f0e)

`// Write a script to return a value to show in the pop-up.`
`// For example, get the average of 4 fields:`
`// Average($feature.SalesQ1, $feature.SalesQ2, $feature.SalesQ3, $feature.SalesQ4)`

`var itemID = '8e5577dfa01142d0a9aa455bb7ed9bf8'`
`var prtl = Portal("https://www.arcgis.com")`
`var buildings = FeatureSetByPortalItem(prtl,itemID, 0)`

`var CountBuildings = Count(Intersects(buildings,$feature))`

`var SegmentArea = AreaGeodetic($feature, 'acres')`

`var BuildingDensity = Round(CountBuildings/SegmentArea)`

`return BuildingDensity`


Estimated Population

![image](https://github.com/user-attachments/assets/2e7bfbee-c0b6-41f1-8c9c-ece506d3190a)

`// get the layer with population values (Census blocks)`
`var portal = Portal('https://arcgis.com')`
`var blocks = FeatureSetByPortalItem(`
    `portal,`
    `'b3642e91b49548f5af772394b0537681',`
    `0,`
    `['P0010001']`
`)`

`// intersect feature with census blocks`
`var xs = Intersects(`
    `$feature,`
    `blocks`
`)`

`// create array of intersected blocks`
`var c_array = []`

`for (var c in xs){`
    `Push(c_array, c['P0010001'])`
`}`

`// remove duplicates`
`var unique_blocks = Distinct(c_array)`

`// concatenate array, return string`

`return Concatenate(sum(unique_blocks))`

### Title

![image](https://github.com/user-attachments/assets/784822f4-2d2f-4212-9384-c20efa7817c3)

### Attachments

![image](https://github.com/user-attachments/assets/3680ef31-8311-4d79-b23b-e83739ac6489)

### Summary Text Box

![image](https://github.com/user-attachments/assets/a6a0c9f2-60bd-433f-8602-5f7361d6d073)

`<p>`
    `<span style="font-size:21px;">Summary</span><br>`
    `<br>`
    `Status: <span><strong>{completion_status}</strong></span><br>`
    `<br>`
    `Mission Type: <span><strong>{mission_type}</strong></span><br>`
    `<br>`
    `Team: <span><strong>{team_name}</strong></span><br>`
    `<br>`
    `Comments: <span><strong>{team_comments}</strong></span><br>`
    `<br>`
    `Work Area Description: <span><strong>{work_area}</strong></span><strong>&nbsp;</strong>`
`</p>`

### Field Lists

![image](https://github.com/user-attachments/assets/f2c2ec37-089d-4149-a96c-d2a0bcf43baa)

![image](https://github.com/user-attachments/assets/b8a6f37d-bc9e-41ad-a24d-df3894a931de)

## Labels

![image](https://github.com/user-attachments/assets/b8563cee-9118-485d-b4c2-0480612e9715)

![image](https://github.com/user-attachments/assets/0c3f77a7-5dea-4ec5-82d4-f5cb6331cd28)

![image](https://github.com/user-attachments/assets/b51351b4-8999-4961-945b-011fd0280c5d)

![image](https://github.com/user-attachments/assets/558f3f43-bf29-4010-bd5c-3e4c6d79a662)

![image](https://github.com/user-attachments/assets/629e097f-e2e2-41d7-a519-c840d0c15fc7)

![image](https://github.com/user-attachments/assets/085875e3-a83d-4ded-8857-8b70aac29e07)

# Layer Refresh Settings
A refresh interval keeps your maps in sync with the latest data while the map is open. It is important to note that a map zoom or pan, usually sends a request to the feature layer and may update the map. But if refresh is turned off - the only way to see new data is to refresh the browser. So even a low frequency refresh (10 minutes) is better than no refresh. See this documentation for more details https://doc.arcgis.com/en/arcgis-online/create-maps/set-refresh-interval-mv.htm
![image](https://github.com/user-attachments/assets/33ef52f6-bbb9-4b56-9257-a052776e8595)

## Dashboard Web Maps and Layers
Since the purpose of the Dashboards is to have "real-time" information, we should set layers to the most frequent setting we can, without sacrificing data store performance. 

For now, let's default to the following. 
* Waypoints = 1 minute
* Tracklogs = 1 minute
* All others = 5 minutes 

## Field Maps Web Maps and Layers
Since the purpose of the Field Maps is to have "real-time" information, we should set layers to the most frequent setting we can, without sacrificing data store performance. 

For now, let's default to the following. 
* Waypoints = 1 minute
* Tracklogs = 1 minute
* All others = 5 minutes

## Intel Manager and All Other Web Maps and Layers 
For most other web maps, there will be plenty of panning and zooming so we can default to 5 minute refresh for all layers.

# Other Layer Symbology
## Search Coverage Symbology
![image](https://github.com/user-attachments/assets/46e33ae0-c7dd-439a-82dd-ce77d8fc9f60)

* Searched #00BC82
* Not Searched #FFA000


## Preliminary Damage Assessment / Geospatial Damage Assessment Colors
<img width="183" height="144" alt="image" src="https://github.com/user-attachments/assets/eaf201b4-2f94-4c84-b91d-43b0c8af6551" />

* No Visible Damage: [267300]
* Affected: [FFFF00]
* Minor: [E69800]
* Major: [FF0000]
* Destroyed: [8400A8]
* Unknown: [n/a], outline: [00FFC5]

## USA Structures Colors
<img width="300" height="280" alt="image" src="https://github.com/user-attachments/assets/9b15c783-efba-4c3d-ac37-04757f86c649" />

* Residential #FFE66E
* Commercial #FF9F9F
* Government #4FB6DA
* Education #FDAD57
* Industrial #BDBDBD
* Other #C9A177
