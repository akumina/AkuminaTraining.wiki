# Applies to
Digital Workplace 3.4 and above

## Overview
When we create a Custom Widget Definition or a Customdataload callback, we can use the Akumina Framework to retrieve data from a list by passing a **request** object to the GetList method of an Akumina.Digispace.Data.SharePoint object. A JSOM call to the Akumina.Digispace.Data.SharePoint.GetList function will follow the format below

```javascript
//request will be the object you pass to the GetList function
var request = {};

//set request properties

//Create instance of Akumina.Digispace.Data.SharePoint
var spcaller = new Akumina.Digispace.Data.SharePoint();

//Call GetList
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
#### Example
```javascript
var request = {};
request.rowLimit = 2;
```

### pagingEnabled
A boolean value that specifies whether or not paging will be enabled for the widget.
#### Example
```javascript
var request = {};
request.pagingEnabled = true;
```

### additionalProperties
A property where you can store additional properties,
#### Example
```javascript
var request = {};
request.additionalProperties = {};
request.additionalProperties.property1 = "Cool Stuff";
request.additionalProperties.property2 = true;
```
### queryFilter
A property where you designate the CAML query filter for your list request. It is recommended you use the CAML Query Builder to construct this. or more details see the [CAML Query Builder](https://github.com/akumina/AkuminaTraining/wiki/CAML-Query-Builder#filter) article.

### viewXml
A property where you can designate the entire CAML query for your list request. If you leave this blank a CAML query will be constructed from the other property values you submitted. It is recommended you use the CAML Query Builder to construct this. For more details see the [CAML Query Builder](https://github.com/akumina/AkuminaTraining/wiki/CAML-Query-Builder) article.

### queryFilter
The CAML query expression that we are passing to the list. We will use the Akumina CAML Query Helper to construct this.

## SuccessHandler
Within the SuccessHandler we will handle the response from the list. Usually this will pertain to iterating through list items retrieved from your query. The code below provides a template for retrieving list items.
```javascript
function Successhandler(response) {
    var utils = Akumina.AddIn.Utilities;
	
	//Create instance of listEnumerator object
    var listEnumerator = response.listItems.getEnumerator();
    var item = {};
	var items = {};
    var itemFound = false;
	//listEnumerator will iterate through all returned items
    while (listEnumerator.moveNext()) {
        var listItem = listEnumerator.get_current();
		
		//retrieve values from specific fields
		var fields = response.selectFields.split(',');
		for (var i = 0; i < fields.length; i++) {
			var fieldName = fields[i];    
			//store value of item from field
			item[fieldName] = listItem.get_item(fieldName);               
		}
		
		//initialize item with values retrieved
		item = 
		{
			"Title": item["Title"]
			//Other fields added in the same manner
		}
		
		items.push(item);
    }
	//return or resolve items
};
```
## ErrorHandler
Error handling will be placed within our ErrorHandler function.