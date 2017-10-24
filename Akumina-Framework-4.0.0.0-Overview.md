## New Features
### Workspaces
A new feature debuting in the 4.0.0.0 release that is fully integrated with Office 365 groups and all of data associated with them. Akumina Workspaces empower users to easily create and manage their own collaboration space. Supporting architecture is shown in the image below.
<insert image of Workspaces here>
Workspaces is only available for Office 365 tenants. More information can be found at [The Akumina Learning Center](http://akumina.com/learning-center/#!Documents/akuminaworkspacesquickstartguide.htm)
### New Site Creator Options
#### Digital Workplace Core Site
The Digital Workplace Core Site deployment only deploys the core framework architecture. This includes:
* SharePoint Lists that support the Core Framework
* Core Style Library content
* The following Site Creator configuration properties:
   * InterChange URL, Query Key
   * Enable AzureAD and AD properties
   * Caching Strategy
   * Debug Mode
   * Search Page Exclusion List
   * Language Neutral List
When upgrading for versions past 4.0.0.0, the upgrade process is run via the Digital Workplace Core Site Deployment.

#### Digital Workplace Foundation Site
The Digital Workplace Foundation Site sets site specific options including
* Logo Image
* Theme
* Google Map Key
As well as deploying Digital Workplace Foundation Site specific pages, widget instances, and content. NOTE - _If the core site is not yet deployed, it will run as part of the Digital Workplace Foundation Site_

#### Add Workspaces to Existing Site
If an instance of AppManager is licensed to support Workspaces, a **Workspaces Featured Enabled** option will appear within the **Digital Workplace Foundation Site** Deployment view.
<insert image of Workspaces Feature>

### Configuration Context
Site Configuration Settings are now cached separately and made available on an AppManager Endpoint. We can refresh the Configuration Cache from within the debug panel.
<insert image of Configuration Cache here>

### New AppManager Jump Points
Within the Front End Widget Manager there are now two additional Jump Points to App Manager.
* **Manage Widget Instance** - Jumps user to the Widget Manager's Widget Instance
* **Related Apps** - Jumps user to the Widget's associated Content App if one exists.
<insert image of Jump Points here>

### Click and Drag Dashboard Page Builder Interface
Within the Dashboard Page, the Page Builder Interface has been added to enable easy customization of Dashboard Widgets. This feature is also available within Workspaces.
<insert image of Page Builder>

### Widget Store
Within the Widget Manager, the Widget Store has been added. The Widget Store enables developers to Share **Custom Widget Definitions** and **Widget Instances** across different AppManager instances.
<insert image of Widget Store Here>

### AutoTranslate for Multilingual
TBD upon completion of Learning Center Article

## Changes from 3.4.0.0
### Information Now Cached to AppManager Endpoint
### Values moved out DigispaceConfigurationIDS_AK list
### Page Life Cycle Core steps now controlled by DigispaceConfigurationIDS_AK



