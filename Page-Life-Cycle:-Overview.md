# Overview
The **Page Life Cycle** is a series of steps that are executed when a user navigates to a page. Steps call a function that can do anything from getting data, populating markup, provide “Loading…” feedback to the user, and updating the User and Configuration Contexts. Step functions have the following structure:
```javascript
function MyCustomStep() {
    //perform step functionality

    //the framework will not go to the next step until you fire this event, so you can get data from an endpoint if needed
    Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');

}
```
## Context Objects
Steps within the page life cycle can retrieve and update information within the Akumina.Digispace.ConfigurationContext and Akumina.Digispace.UserContext objects.

### Akumina.Digispace.ConfigurationContext
The Akumina.Digispace.ConfigurationContext is an object that stores information about the current Digital Workplace Site. The following properties are available to retrieve from OOB.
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

### Akumina.Digispace.UserContext
The Akumina.Digispace.UserContext is an object that stores information about the current User. We can retrieve information from the UserContext to create a user specific experience. The following properties are available to retrieve from OOB:
* userSharePointGroups
* userGroups
* userProperties
* Department
* AdditionalDepartments
* DisplayName
* City
* JobTitle
* State
* PostalCode
* GraphUserId
* LoginName
* Photo
* IsExternal
* CanEditPage
* IsLiveMode
