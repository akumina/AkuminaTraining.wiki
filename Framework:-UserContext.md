## Overview
The **UserContext** is an object accessible throughout the Akumina Foundation Site that stores information about the current User. The UserContext object is initialized during the Page Life Cycle and grabs its user metadata from the People Directory Source, be it the Azure Active Directory, SharePoint Profiles, or a custom user source. The UserContext can be called from within widget code or the Page Life Cycle to create a user specific experience.

![User Context](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/UserContext.png)

### Retrieving Data
We can retrieve data from a UserContext property by calling the **Akumina.Digispace.UserContext** object followed by the name of the desired property. Use the example below as a model:

```javascript
//Get the login name property
var property = Akumina.Digispace.UserContext.LoginName;

//Display in console
console.log(property);
```

### Storing Data
We can store data in a UserContext property by calling the **Akumina.Digispace.UserContext** object followed by the name of the desired property. Use the example below as a model:

```javascript
//Assign data to a property
//We can create our own property here
var customProperty = "UserContext is FUN";
Akumina.Digispace.UserContext.OurProperty = customProperty;

//Display in console
console.log(Akumina.Digispace.UserContext.OurProperty);
```

## Out-Of-The-Box Properties
The UserContext object comes with multiple out-of-the-box properties, we list them below.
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