# Applies to
Digital Workplace 3.4 and above

## Overview
When we create a Custom Widget Definition or a Customdataload callback, we can use the Akumina Framework to retrieve data from a list by passing a **request** object to the GetList method of an Akumina.Digispace.Data.SharePoint object. A JSOM call to the Akumina.Digispace.Data.SharePoint.GetList function will follow the format below

```javascript
//request will be the object you pass to the GetList function
var request = {};

//set request properties

//Create instance of
var spcaller = new Akumina.Digispace.Data.SharePoint();
spcaller.GetList(request).then(function (data) {
        //retrieve response from the object returned
	var response = data.response;
        //pass reponse data to Success Handler
	SuccessHandler(response);
}, function (error) {
	ErrorHandler(error.sender, error.args);
})
```
 
## Request Properties

### listName
The name of the list from which we want to retrieve data. This is passed as a string.

#### Example
```javascript
var request = {};
request.listName = "Sample_AK";
```

### selectFields
The fields we are retrieving from the list. This is passed as a continuous string with values separated by commas.

#### Example
```javascript
var request = {};
request.selectFields = ["ID", "Title", "AkNumber"].join(",");
```
### isRoot
A boolean value that specifies whether or not the list is on the root site collection.

#### Example
```javascript
var request = {};
request.isRoot = true;
```

### rowLimit
The number of rows to retrieve. You will need to pass a number to this property.



The following properties that we pass to the list request are used to build the CAML Query. For more details see the [CAML Query Builder](https://github.com/akumina/AkuminaTraining/wiki/CAML-Query-Builder) article.


### queryFilter
The CAML query expression that we are passing to the list. We will use the Akumina CAML Query Helper to construct this.

### orderBy

### isPagedResult

### PageManager

### preloadCallback