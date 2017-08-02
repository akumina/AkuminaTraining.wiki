# Thought Process around Pre-Implementation and Post-Implementation modes

The Akumina framework ships and executes by default in 'Pre-Implementation' mode.   This means all page lifecycle steps of the framework make queries against the Sharepoint list.  This is done for easy configuration and quick setup.  This does provide some overhead that can be eliminated.  Most often times, when ready to go live, these lists are RARELY updated.  So we typically like to offload this data to the JS code itself.. Rather than query the list on every uncached page load.  For instance, one of the main lists for easy configuration which drives the entire framework is the 'DigispaceConfigurationIDS_AK' list.  This list contains configuration data.  This data should really NEVER change once launched...  so there is no need to keep it in the list.  It can be offloaded as configuration variables in Code.

We have taken the time to outline every list that gets queried in the page life cycle of the Akumina Framework.

# Debugging the current performance of the framework
In order to determine which direction to go in terms of tweaking the page lifecycle, you first must determine which steps may be acting up, or not as performant as expected.  These timings can vary based on tenant, site collection, time of day, o365 performance, internet connection, etc..
`Akumina Loader Executing LOAD SP.ClientContext: 0.64892578125ms
digitalworkplace.min.js:569 Akumina Loader Executing on ExecuteOrDelayUntilBodyLoaded: 37.611083984375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Auto Clear Local Cache(id-krc3hy8a1hq): 1.612060546875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Custom SetConfig(id-krc3hy8a1hq): 0.304931640625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Custom LoadWidgetTypes(id-krc3hy8a1hq): 1.090087890625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Custom LoadLanguages(id-krc3hy8a1hq): 0.578857421875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Display Loader(id-krc3hy8a1hq): 1.743896484375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Fetching Digispace Configuration(id-krc3hy8a1hq): 0.10498046875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Get Extra LanguageNeutral Lists(id-krc3hy8a1hq): 0.071044921875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Fetching Async Lists(id-krc3hy8a1hq): 1806.72998046875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Detect Multiple SiteVisible Languages(id-krc3hy8a1hq): 1.48681640625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Load User Language Settings(id-krc3hy8a1hq): 0.155029296875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Getting Async HTML(id-krc3hy8a1hq): 0.417724609375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Event Subscription(id-krc3hy8a1hq): 12.212158203125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step SetSearchVariablesInContext(id-krc3hy8a1hq): 0.093017578125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step BindSearchBox(id-krc3hy8a1hq): 0.832275390625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Set Site Theme(id-krc3hy8a1hq): 1.06005859375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Validating Interchange Query Key(id-krc3hy8a1hq): 0.074951171875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Index Page Data(id-krc3hy8a1hq): 0.055908203125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Fetching Page Permissions(id-krc3hy8a1hq): 0.51806640625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Getting Footer Markup template(id-krc3hy8a1hq): 0.104248046875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Display Site Logo(id-krc3hy8a1hq): 0.35595703125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Initialize Search Page(id-krc3hy8a1hq): 0.054931640625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Initializing Rail(id-krc3hy8a1hq): 0.085205078125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Initialize Search Fields(id-krc3hy8a1hq): 0.055908203125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Set Department Site Color(id-krc3hy8a1hq): 0.0771484375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Prepare Widgets List(id-krc3hy8a1hq): 2.806884765625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Initialize Widgets(id-krc3hy8a1hq): 11.45703125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Initialize Generic Controls(id-krc3hy8a1hq): 2.865966796875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Load Dashboard Widgets(id-krc3hy8a1hq): 0.11181640625ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Display Sharepoint Bar(id-krc3hy8a1hq): 2.079833984375ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Debug Info(id-krc3hy8a1hq): 0.26611328125ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Init Tray(id-krc3hy8a1hq): 1.623779296875ms
digitalworkplace.min.js:569 Akumina Loader Executing Step Resume Main Window Loader(id-krc3hy8a1hq): 0.200927734375ms
`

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

* Validate Interchange query key (this step is not needed once the query key is functioning)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_VALIDATEINTERCHANGEKEY = false;
````

* Fetch dashboard widgets for use on the dashboard (this step is not needed if the dashboard is not in use)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADDASHBOARDWIDGETS = false;
````

* Initialize the rail (this step is not needed if the OOB foundation site RAIL is not used)

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_INITRAIL = false;
````

* Fetching the DigispaceConfiguration from the 'DigispaceConfigurationIDS_AK' list (this step can be disabled, but you MUST supply a new step that sets the correct values or the framework will fail to load)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHCONFIGCONTEXT = false;
````

* Fetching the InterchangeLoginURL - this queries the App Catalog and pulls back the App found in the site collection that contains the name 'Interchange' (this step can be disabled, but you MUST supply the correct Variable in the Configuration Context so that widgets / features that use this will not break)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_GETINTERCHANGELOGINURL = false;
````

* For NON MULTI-LINGUAL sites - Fetching the en-us.js TOKEN file - (this step can be disabled if your site is only going be in English, the en-us.js contents can be brought into the custom.js file, or a file of your choice, instead of the framework dynamically loading this file, you MUST supply the contents of this file or the tokens in the OOB views will not 
be properly replaced)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS = false;
````

* For MULTI-LINGUAL sites - Fetching the enabled languages from the 'Languages_AK' list (this step can be disabled if you are done configuring the languages that will be used on the site, there is no need to query this list, you MUST supply a new step that sets the enabled languages or the framework will fail to function)
  * Replacement step code

````Javascript
Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHLANGUAGES = false;
````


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


