## Overview
The **ConfigurationContext** is an object accessible throughout the Akumina Foundation Site that stores information about Akumina Foundation Site. As of 4.0.0.0, the Configuration Context object draws its data from an AppManager endpoint.

## Initializing the Configuration Cache
The 


## Viewing your Configuration Context object
To view all properties currently stored within your ConfigurationContext simply type the following object into your console on a site with Digital Workplace Core deployed. A JSON Object will be returned.
```javascript
Akumina.Digispace.ConfigurationContext
```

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
