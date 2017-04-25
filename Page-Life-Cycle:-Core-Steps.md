## Applies to
Akumina Foundation 3.3.0.0 and later

## Overview
The Akumina Framework has the following steps built into its core. The core step names are listed in order of execution.

## Auto Clear Local Cache
Clears the local cache while saving the current site id and site url.

**Events fired:**
* /loader/onexecuted/

## Display Loader
Checks if there are any cached steps. If not, displays the loader icon.

**Events fired:**
* /loader/showloading/
* /loader/onexecuted/

## Fetching Digispace Configuration
Loads the Digispace Configuration values from the DigispaceConfigurationIDS_AK list into the current Akumina.Digispace.ConfigurationContext object. 

**Events fired:**
* /loader/onexecuted/

## Fetching Async Lists
Initiates several asynchronous steps
### GetWidgetTypes
Returns the Widget types registered in Widgets_AK
### GetWidgetInstances
Returns the Widget Instances from WidgetProperties_AK
### GetActiveLanguages
Retrieves Languages that are enabled on the site
### SetInterchangeLoginURL
Sets Interchange Login URL


## Detect Multiple SiteVisible Languages
Determines whether or not the site has Multilingual enabled and sets a flag within the Akumina.Digispace.ConfigurationContext object accordingly

**Events fired:**
* /loader/onexecuted/

## Load User Language Settings
Determines the language to be used on the site from the UserContext. Loads the language specific script.

**Events fired:**
* /loader/onexecuted/

## Getting Additional Markup template
Loads AdditionalMasterMarkup.html and appends it to the page.

**Events fired:**
* /loader/onexecuted/

## Event Subscription
The /genericlistcontrol/loaded/ event is subscribed and will render widgets on the dashboard when fired.

**Events fired:**
* /loader/eventsubscription/
* /loader/onexecuted/

## Set Site Theme
Appends the selected theme css to the page.

**Events fired:**
* /loader/onexecuted/

## Validating Interchange Query Key
Validates the Interchange Query Key.

**Events fired:**
* /loader/onexecuted/

## Get Loading Template
Retrieves Loading.html and saves it within the Akumina.Digispace.ConfigurationContext object

**Events fired:**
* /loader/onexecuted/

## Index Page Data
Reindexes the PageData_AK list

**Events fired:**
* /loader/onexecuted/

## Getting Interchange LoginURL
Retrieves the Interchange Login URL and sets it to the cache.

**Events fired**
* /loader/onexecuted/

## Getting Graph Token
If Azure AD is enabled, the Graph Token is retrieved.

**Events fired:**
* /loader/onexecuted/

## Fetching User Properties
If Azure AD is enabled, fetch user properties. Else, just fetch the page level permissions

**Events fired:**
* /loader/onexecuted/

## Fetching Page Permissions
If the Fetch Page Permissions flag is enabled in the Configuration Context, page level permissions are set within the User Context.

**Events fired**
* /loader/onexecuted/

## Prepare Widgets List
Retrieves Widget Instances associated with the site language.

**Events fired**
* /loader/onexecuted/

## Initialize Widgets
Initializes widget instances on the page.

**Events fired:**
* /loader/onexecuted/

## Initialize Generic Controls
Calls init functions for OOB widgets

**Events fired:**
* /loader/onexecuted/

## Load Dashboard Widgets
Loads Dashboard Widgets from DashboardWidgets_AK and initializes them

**Events fired:**
* /loader/onexecuted/

## Display Sharepoint Bar
Displays or Hides SharePoint Bar depending on a flag
 
**Events fired:**
* /loader/handlesharepointbar/
* /loader/onexecuted/

## Debug Info
Binds the Debug window to ctrl+up and the Widget Manager to ctrl+down

**Events fired:**
* /loader/onexecuted/

## Init Tray
Initializes Akumina Editing buttons in the bottom left corner

**Events fired:**
* /loader/onexecuted/

## Resume Main Window Loader
Calls Main Window Loader to resume progress if all iframe loaders are finished.

**Events fired:**
* /loader/onexecuted/

## Auth Set Akumina Logo
While on the AuthServicePage, this step sets the logo

**Events fired:**
* /loader/onexecuted/

## References
To learn how to customize the Page Life Cycle using the Akumina Framework see the following articles:
* [Appending Additional Markup](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Appending-Additional-Markup)
* [Adding Custom Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)
* [Execution Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)
* [Accessing UserContext](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-UserContext)
* [Hello World Step](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Hello-World-Step)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Overview)
* [Accessing a List](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-a-List)
* [Akumina Foundation Shipped Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Akumina-Foundation-Shipped-Site-Steps)