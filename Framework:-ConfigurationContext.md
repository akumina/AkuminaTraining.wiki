## Overview
The **ConfigurationContext** is an object accessible throughout the Akumina Foundation Site that stores information about the configuration of the Akumina Foundation Site. Data for the ConfigurationContext is drawn from the DigispaceConfigurationIDS_AK and is initialized when the Akumina Foundation Site is deployed.

### Retrieving Data
We can retrieve data from a ConfigurationContext property by calling the **Akumina.Digispace.ConfigurationContext** object followed by the name of the desired property. Use the example below as a model:

```javascript
//Get the theme property
var property = Akumina.Digispace.ConfigurationContext.Theme;

//Display in console
console.log(property);
```

### Storing Data
We can store data in a UserContext property by calling the **Akumina.Digispace.ConfigurationContext** object followed by the name of the desired property. Use the example below as a model:

```javascript
//Assign data to a property
//We can create our own property here
var customProperty = "ConfigurationContext is COOL";
Akumina.Digispace.ConfigurationContext.OurProperty = customProperty;

//Display in console
console.log(Akumina.Digispace.ConfigurationContext.OurProperty);
```

## Out-Of-The-Box Properties
The ConfigurationContext object comes with multiple out-of-the-box properties that are populated by the Akumina Foundation Site automatically. We list them below.
* Settings
* TemplateFolderName
* TemplateCoreFolderName
* GraphClientId
* GraphSubscriptionId
* SiteLogoObj
* InterchangeURL
* InterchangeLoginURL
* CachingStrategyInterval
* DepartmentSiteMap
* GoogleMapKey
* SkypeApiKey
* SkypeApiKeyCC
* TenantUrl
* EnableAzureAD
* EnableDebugMode
* InterchangeQueryKey
* Theme
* SearchPageExclusionList
* IsMultiLingualEnabled