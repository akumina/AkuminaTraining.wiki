## Overview
The Akumina.Digispace.UserContext is an object that stores information about the current User. We can retrieve information from the UserContext to create a user specific experience. 

### Retrieving Data
We can access data stored in a UserContext property by calling the **Akumina.Digispace.UserContext** object followed by the name of the desired property. Use the example below as a model:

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
The following properties are available to retrieve from OOB:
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