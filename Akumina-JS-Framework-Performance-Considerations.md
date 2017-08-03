# Thought Process around Pre-Implementation and Post-Implementation modes

The Akumina framework ships and executes by default in 'Pre-Implementation' mode.   This means all page lifecycle steps of the framework make queries against the Sharepoint list.  This is done for easy configuration and quick setup.  This does provide some overhead that can be eliminated.  Most often times, when ready to go live, these lists are RARELY updated.  So we typically like to offload this data to the JS code itself.. Rather than query the list on every uncached page load.  For instance, one of the main lists for easy configuration which drives the entire framework is the 'DigispaceConfigurationIDS_AK' list.  This list contains configuration data.  This data should really NEVER change once launched...  so there is no need to keep it in the list.  It can be offloaded as configuration variables in Code.

We have taken the time to outline every list that gets queried in the page life cycle of the Akumina Framework.

***

# Debugging the current performance of the framework
In order to determine which direction to go in terms of tweaking the page lifecycle, you first must determine which steps may be acting up, or not as performant as expected.  These timings can vary based on tenant, site collection, time of day, o365 performance, internet connection, etc..

Perform the following tasks in the browser to get the following sample output.(We typically like to disable the Graph feature in the DigispaceConfigurationIDS_AK by setting EnableAzureAD to false, this will help with reading the console more clearly)
* Developer Tools
* Console Tab
* CTRL+UP arrow, Refresh All (localStorage.clear())
* Reload the page
* Filter your console for the keyword 'executing'

```
Akumina Loader Executing LOAD SP.ClientContext: 105.229248046875ms
Akumina Loader Executing on ExecuteOrDelayUntilBodyLoaded: 143.449951171875ms
Akumina Loader Executing Step Auto Clear Local Cache(id-49ztgw2i7jy): 0.875ms
Akumina Loader Executing Step Display Loader(id-49ztgw2i7jy): 1.14892578125ms
Akumina Loader Executing Step Fetching Digispace Configuration(id-49ztgw2i7jy): 472.97705078125ms
Akumina Loader Executing Step Get Extra LanguageNeutral Lists(id-49ztgw2i7jy): 0.0498046875ms
Akumina Loader Executing Step Fetching Async Lists(id-49ztgw2i7jy): 1067.14892578125ms
Akumina Loader Executing Step Detect Multiple SiteVisible Languages(id-49ztgw2i7jy): 0.06201171875ms
Akumina Loader Executing Step Load User Language Settings(id-49ztgw2i7jy): 248.154052734375ms
Akumina Loader Executing Step Getting Async HTML(id-49ztgw2i7jy): 196.277099609375ms
Akumina Loader Executing Step Event Subscription(id-49ztgw2i7jy): 0.072998046875ms
Akumina Loader Executing Step Set Site Theme(id-49ztgw2i7jy): 0.858154296875ms
Akumina Loader Executing Step Validating Interchange Query Key(id-49ztgw2i7jy): 110.068115234375ms
Akumina Loader Executing Step Index Page Data(id-49ztgw2i7jy): 0.0419921875ms
Akumina Loader Executing Step Fetching Page Permissions(id-49ztgw2i7jy): 0.423095703125ms
Akumina Loader Executing Step Getting Footer Markup template(id-49ztgw2i7jy): 238.807861328125ms
Akumina Loader Executing Step Display Site Logo(id-49ztgw2i7jy): 0.42529296875ms
Akumina Loader Executing Step Initialize Search Page(id-49ztgw2i7jy): 0.052734375ms
Akumina Loader Executing Step Initializing Rail(id-49ztgw2i7jy): 163.06494140625ms
Akumina Loader Executing Step Initialize Search Fields(id-49ztgw2i7jy): 2.178955078125ms
Akumina Loader Executing Step Set Department Site Color(id-49ztgw2i7jy): 0.090087890625ms
Akumina Loader Executing Step Prepare Widgets List(id-49ztgw2i7jy): 3.256103515625ms
Akumina Loader Executing Step Initialize Widgets(id-49ztgw2i7jy): 11.791015625ms
Akumina Loader Executing Step Initialize Generic Controls(id-49ztgw2i7jy): 2.423095703125ms
Akumina Loader Executing Step Load Dashboard Widgets(id-49ztgw2i7jy): 313.876953125ms
Akumina Loader Executing Step Display Sharepoint Bar(id-49ztgw2i7jy): 1.787109375ms
Akumina Loader Executing Step Debug Info(id-49ztgw2i7jy): 0.17919921875ms
Akumina Loader Executing Step Init Tray(id-49ztgw2i7jy): 1.3681640625ms
Akumina Loader Executing Step Resume Main Window Loader(id-49ztgw2i7jy): 0.118896484375ms
```
To get the overall Akumina Framework load time, perform the following steps
* Developer Tools
* Console Tab
* CTRL+UP arrow, Refresh All (localStorage.clear())
* Reload the page
* Filter your console for the keyword 'framework'

```
Akumina Framework: 2883.177978515625ms
```


The 'heaviest' calls of the framework are done in the step 'Fetching Async Lists'. This step performs the following queries (in parallel)
* Fetches UserProperties from SP or Graph
* Fetches Widget definitions from 'Widgets_AK'
* Fetches Widget instances from 'WidgetProperties_AK'
* Fetches available languages from 'Languages_AK'

In the below section we cover how to 'offline' these queries, or put them in a 'post-implementation' mode. For example, the 'Languages_AK' list and 'Widgets_AK' list rarely update after go live, as they normally take an implementation cycle when adding or modifying them.  Either way, these changes can be done 'post-live', they are done by modifying a few lines of JS code.

***

# Integration points

## Using LoaderConfiguration
The LoaderConfiguration class allows a developer to set the ConfigurationContext before the rest of the steps in the page lifecycle execute.  The LoaderConfiguration is automatically detected by the framework.  This is the best spot to turn on and off steps, or enable logging
You can name the .Custom anything you wish.  The framework will execute the Init() method on anything in the namespace 'LoaderConfiguration' ... ie LoaderConfiguration.ClientName would also be fine

```Javascript
var LoaderConfiguration = LoaderConfiguration || {}

if ((typeof LoaderConfiguration.Custom) === 'undefined') {
	//Add shipped steps to loader
	LoaderConfiguration.Custom = {
		Init: function (config) {
			Akumina.AddIn.Logger.WriteInfoLog('LoaderConfiguration.Custom.Init');
		}
	}
}
````

# Page lifecycle steps that can be switched to "Post Implementation" mode

### Validate Interchange query key
(this step is not needed once the query key is functioning)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_VALIDATEINTERCHANGEKEY = false;
````


### Fetching the DigispaceConfiguration from the 'DigispaceConfigurationIDS_AK' list
(this step can be disabled, but you MUST supply a new step that sets the correct values or the framework will fail to load)
  * [Replacement step code](#LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT = false;
````

### Fetching the Enabled Languages from the 'Languages_AK' list
(this step can be disabled, but you MUST supply a new step that sets the correct values or the framework will fail to load)
  * Replace step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHLANGUAGES = false;
````

### Fetching the Enabled Widget Definitions from the 'Widgets_AK' list
(this step can be disabled, but you MUST supply a new step that sets the correct values or the framework will fail to load)
  * Replace step code
````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADWIDGETSTYPES = false;
````


### Fetching the InterchangeLoginURL - this queries the App Catalog and pulls back the App found in the site collection that contains the name 'Interchange'
(this step can be disabled, but you MUST supply the correct Variable in the Configuration Context so that widgets / features that use this will not break)
  * [Replacement step code](#LOADER_STEPS_ENABLE_GETINTERCHANGELOGINURL)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_GETINTERCHANGELOGINURL = false;
````

### Fetch dashboard widgets for use on the dashboard
(this step is not needed if the dashboard is not in use)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADDASHBOARDWIDGETS = false;
````

### Initialize the rail
(this step is not needed if the OOB foundation site RAIL is not used)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_INITRAIL = false;
````

### For NON MULTI-LINGUAL sites - Fetching the en-us.js TOKEN file
(this step can be disabled if your site is only going be in English, the en-us.js contents can be brought into the custom.js file, or a file of your choice, instead of the framework dynamically loading this file, you MUST supply the contents of this file or the tokens in the OOB views will not 
be properly replaced)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS = false;
````

### For MULTI-LINGUAL sites - Fetching the enabled languages from the 'Languages_AK' list
(this step can be disabled if you are done configuring the languages that will be used on the site, there is no need to query this list, you MUST supply a new step that sets the enabled languages or the framework will fail to function)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHLANGUAGES = false;
````

### Download the Core/Loading.html template step
(this dynamically downloads the template and sets the LoadingTemplateHtml propery of the ConfigurationContext, there is no need for this step if post launch, as it will be rarely changed)
  * [Replacement step code](#LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_GETLOADINGTEMPLATE = false;
````



### Download the Core/AdditionalMasterMarkup.html template step
(this dynamically downloads the template and throws it and the end of the >body< tag, there is no need for this step if post launch, as it will be rarely changed)
  * Take the contents of this file and put in the master page right before the end of the closing >body< tag

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_GETADDITIONALMARKUP = false;
````



### Download the FooterMarkup.html template step
(this dynamically downloads the template and throws it and the end of the >body< tag, there is no need for this step if post launch, as it will be rarely changed)
  * Take the contents of this file and put in the master page right before the end of the closing >body< tag

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_GETFOOTERMARKUP = false;
````



***
# Replacement Step Code
As always, if you are going to disable a step required by the framework, make sure that you are adding a replacement step using the following integration point - [creating a custom step](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)

````Javascript
//You can also create multiples, ie  AdditionalSteps.MyAdvancedSteps, AdditionalSteps.SomethingElse, it will always run  AdditionalSteps.XXYY.Init()
if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
    AdditionalSteps.MoreSteps = {
        Init: function () {
            var steps = [];
            //console.log('AdditionalSteps.MoreSteps.Init');
            steps.push({ stepName: "Auto Clear Local Cache", additionalSteps: [{ name: "My Custom Step", callback: AdditionalSteps.MoreSteps.MyCustomStep }] });
          
            return steps;
        }
     }
}

````
## Replace the LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT step
<a name="LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT"></a>
You can get the values for the following keys directly from the DigispaceConfigurationIDS_AK list
````Javascript

if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
    AdditionalSteps.MoreSteps = {
        Init: function () {
            var steps = [];
            steps.push({ stepName: "Auto Clear Local Cache", additionalSteps: [{ name: "Custom SetConfig", callback: AdditionalSteps.MoreSteps.SetConfig }] });
            return steps;
        },
        SetConfig: function () {

            Akumina.Digispace.ConfigurationContext.GraphSubscriptionId = "";
            Akumina.Digispace.ConfigurationContext.GraphClientId = "";
            Akumina.Digispace.ConfigurationContext.SkypeApiKey = "";
            Akumina.Digispace.ConfigurationContext.SkypeApiKeyCC = "";
            Akumina.Digispace.ConfigurationContext.AADClientSecret = "NOTNEEDEDONFRONTEND";
            Akumina.Digispace.ConfigurationContext.AADTenantName = "NOTNEEDEDONFRONTEND";
            Akumina.Digispace.ConfigurationContext.InterchangeURL = "";
            Akumina.Digispace.ConfigurationContext.InterchangeQueryKey = "";
            Akumina.Digispace.ConfigurationContext.SiteLogoObj = '{"default": "/Style%20Library/DigitalWorkPlace/img/site-logo.png","en-us": "/Style Library/DigitalWorkPlace/Images/GE Johnson Logo.png"}';
            Akumina.Digispace.ConfigurationContext.CachingStrategy = "medium";
            Akumina.Digispace.ConfigurationContext.SiteDepartmentMap = '[{"SiteId":"","SiteName":"","Department":""}]';
            Akumina.Digispace.ConfigurationContext.GoogleMapKey = "";
            Akumina.Digispace.ConfigurationContext.EnableAzureAD = true;
            Akumina.Digispace.ConfigurationContext.EnableDebugMode = true;
            Akumina.Digispace.ConfigurationContext.Theme = "white";
            Akumina.Digispace.ConfigurationContext.SearchPageExclusionList = "pages/search.aspx,pages/discussnew.aspx,pages/pagenotfoundError.aspx,pages/Logout.aspx";
            Akumina.Digispace.ConfigurationContext.TemplateFolderName = "DigitalWorkPlace";
            Akumina.Digispace.ConfigurationContext.IsMultiLingualEnabled = false;
            Akumina.Digispace.ConfigurationContext.LanguageNeutralLists = JSON.parse('{"siteneutral": ["VideoGallery_AK", "Favorites_AK", "IDS_AK", "AppDisplayOrder_AK", "Comments_AK", "WorkflowApproval_AK", "Forms_AK", "FormSubmissions_AK", "Apps_AK", "MyDashboard_AK", "Widgets_AK", "WidgetViews_AK", "DigispaceConfigurationIDS_AK", "DashboardWidgets_AK", "DashboardWidgetProperties_AK", "Languages_AK", "Banner_AK","DeptNews_AK"]}');


            Akumina.Digispace.ConfigurationContext.InterchangeLoginURL = __getTemplatePrefix() + "/_layouts/15/appredirect.aspx?instance_id=";
            Akumina.Digispace.ConfigurationContext.LoadingTemplateHtml = "<div>Loading...</div>";

            Akumina.Digispace.ConfigurationContext.GraphRedirectUrl = Akumina.Digispace.SiteContext.SiteAbsoluteUrl;
            Akumina.Digispace.ConfigurationContext.TemplateURLPrefix = Akumina.Digispace.SiteContext.SiteAbsoluteUrl;
	    Akumina.Digispace.ConfigurationContext.WidgetInstanceSiteUrl = Akumina.Digispace.SiteContext.SiteAbsoluteUrl;
	    Akumina.Digispace.ConfigurationContext.RemoteListSiteUrl = Akumina.Digispace.SiteContext.SiteAbsoluteUrl;
	    Akumina.Digispace.ConfigurationContext.DashboardInstanceSiteUrl = Akumina.Digispace.SiteContext.SiteAbsoluteUrl;

            var miniConfiguration = {};
            miniConfiguration['clientid'] = Akumina.Digispace.ConfigurationContext.GraphClientId;
            miniConfiguration['subscriptionid'] = Akumina.Digispace.ConfigurationContext.GraphSubscriptionId;
            miniConfiguration['enableazuread'] = Akumina.Digispace.ConfigurationContext.EnableAzureAD.toString();

            Akumina.AddIn.Cache.Set(Akumina.Digispace.ConfigurationContext.getCacheKeyLanguageNeutral('configurationcontext'), miniConfiguration, Akumina.AddIn.Constants.HOUR_CACHE_EXPIRATION);

            Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
        }
    }
}
````

## Replace the LOADER_STEPS_ENABLE_GETINTERCHANGELOGINURL step
<a name="LOADER_STEPS_ENABLE_GETINTERCHANGELOGINURL"></a>
You can get the instanceid of your interchange app by clicking on the App in the site contents of the site collection, you can take the instanceid off of the querystring (it will always be a guid)
````Javascript
Akumina.Digispace.ConfigurationContext.InterchangeLoginURL = __getTemplatePrefix() + "/_layouts/15/appredirect.aspx?instance_id={}";
````



***
# CDN

The Akumina team has experienced various latency throughout the day trying to access resources coming out of the Style Library.  This includes requests to images / javascript and css files.  We have found that off loading these requests to a CDN has increased performance across the board. Not to mention, there is a browser restriction on how many requests can go out to the same TLD (Top Level Domain) at the same time.  This restriction can range anywhere from 6-20 depending on the browser and can be attributed too "Stalled" requests.  Making the requests come from a CDN URL allows this request limit to be avoided, ie,  10 requests go out to tenanturl.sharepoint.com and another 10 requests can go out to publiccdn.sharepointonline.com/tenanturl

**Lucky for us, Sharepoint provides us an OOB / Free of charge (as of 8/1/17) automatic syncing and routing to a public CDN.  **

You can find all the information on public and private CDN's on the [MS website](https://support.office.com/en-us/article/Use-the-Office-365-content-delivery-network-with-SharePoint-Online-bebb285f-1d54-4f79-90a5-94985afc6af8)

We have done this work often, so here is a quick step by step on how to enable the public CDN on your tenant 
*Note: This enable the CDN across all your site collections and apply the the "Style Library" and "MasterPages" library automatically

* Set-SPOTenantCdnEnabled -CdnType Public -Enable $true 
* Get-SPOTenantCdnOrigins -CdnType Public
You should see the following:
` Get-SPOTenantCdnOrigins -CdnType Public
*/MASTERPAGE
*/STYLE LIBRARY`

To Disable: run the following command

* Set-SPOTenantCdnEnabled -CdnType Public -Enable $false

If you want to support more libraries, run the following command:

* Add-SPOTenantCdnOrigin -CdnType Public -OriginUrl "sites/{SiteCollectionName}/MyCustomLibrary"


