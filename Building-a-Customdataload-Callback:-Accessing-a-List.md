# Accessing a List
In this widget we will manually access a list using a Customdataloadcallback

## Screenshot
![image 11](https://akumina.azureedge.net/wiki/training/images/customdataload/image11.png)

## How to Deploy
1. Create the Sample_AK list within your Digital Workplace site. The Sample_AK list will need an additional text field called ‘Value’
2. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
3. Paste the Customdataload Callback within digitalworkplace.custom.js
4. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
5. *Only if you have not completed the Hello World example on this site:* In the Management Apps tab of AppManager, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (ListItems.html). Click “Save”. 
6. *Only if you have not completed the Hello World example on this site:* In the Management Apps tab of AppManager, click on the Widget Manager app. Then in the list of Widgets find the GenericList widget. Click Edit. Add our newly added templates to the WidgetViews field. Refer to the values in the Widget Manager – Widget Definition section 
7. In the Manage Widgets window, find the GenericList widget and click its ‘View Instances’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
8. Copy the Widget Snippet of your Widget Instance.
9. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
10. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
11. Refresh the page. You will see your widget displaying items from Sample_AK

## List
![image 12](https://akumina.azureedge.net/wiki/training/images/customdataload/image12.png)

## Customdataload Callback
```javascript
function MyCustomDataCallback(listRequest, def) {
    var me = this;
	
    var utils = Akumina.AddIn.Utilities;
    var web;
    var context = new SP.ClientContext();//.get_current();

    web = context.get_web();

    var list = web.get_lists().getByTitle(listRequest.listName);
    var camlQuery = new SP.CamlQuery();
    var query = listRequest.viewXml;

    if (utils.IsNullOrEmpty(query)) {
        query = SP.CamlQuery.createAllItemsQuery();
    }

    camlQuery.set_viewXml(query);
    listRequest.listItems = list.getItems(camlQuery);
    if (!utils.IsNullOrEmpty(listRequest.selectFields)) {
        context.load(listRequest.listItems, 'Include(' + listRequest.selectFields + ')');
    } else {
        listRequest.listFields = list.get_fields();
		context.load(listRequest.listFields);
        context.load(listRequest.listItems);
    }
    Akumina.AddIn.Logger.logSPCall('MyCustomDataCallback');
    context.executeQueryAsync(
		Function.createDelegate(me, function () { CustomDataSuccesshandler(listRequest, def); }),
		Function.createDelegate(me, function (sender, args) {
		    Akumina.AddIn.Logger.WriteErrorLog('Request failed. ' + args.get_message() + '\n' + args.get_stackTrace());
		    CustomDataErrorhandler(listRequest, def);
		})
	);
}

function CustomDataSuccesshandler(listRequest, def) {
	var listEnumerator = listRequest.listItems.getEnumerator();
	var result = {};
	result.Items = [];
	result.ListName = listRequest.listName;
	
	while (listEnumerator.moveNext()) {
        var listItem = listEnumerator.get_current();
		var item = {};
        if (typeof listRequest.listFields != 'undefined') {
            var fields = listRequest.listFields.getEnumerator();
            while (fields.moveNext()) {
                var fieldName = fields.get_current().get_staticName();
                if (!Akumina.AddIn.Configuration.containsInExcludeField(fieldName)) {// containsInExcludeFieldForGenericItem(fieldName)) {
                    item[fieldName] = listItem.get_item(fieldName);
                }
            }
        }
        else {
            var fields = listRequest.selectFields.split(',');
            for (var i = 0; i < fields.length; i++) {
                var fieldName = fields[i];
                if (!Akumina.AddIn.Configuration.containsInExcludeField(fieldName)) {
                    item[fieldName] = listItem.get_item(fieldName);
                }
}
        }
        item =
		{
		    "Key": item["Title"],
		    "Value": item["Value"]
		}

		result.Items.push(item);
    }
	
	def.resolve({ response: result });
   
}
	
function CustomDataErrorhandler(listRequest, def) {
	def.reject();
}
```
## Template
We will be using the ListItems.html template from the [Hello World Sample](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Hello-World#template)

## Widget Manager - Widget Definition

We are using the same view as the [Hello World Sample](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Hello-World#widget-manager---widget-definition)

## Widget Manager - Widget Instance
![image 13](https://akumina.azureedge.net/wiki/training/images/customdataload/image13.png)
![image 14](https://akumina.azureedge.net/wiki/training/images/customdataload/image14.png)

### Title
ListItems CustomData

### WidgetProperties

##### selectfields
Title,Value

##### listname
Sample_AK

##### callbackmethod
MyCustomDataCallback

##### callbacktype
customdataload

### WidgetOptions

#### ListItems

##### Display View
Checked

##### Selected View
Selected

## Widget Manager - Widget Snippet
![image 15](https://akumina.azureedge.net/wiki/training/images/customdataload/image15.png)

## References
See the articles below for more on the Customdataload callback
* [Hello World](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Hello-World)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Building-a-Customdataload-Callback:-Overview)
* [Accessing a List on a Different Site](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Accessing-a-List-from-a-Different-Site)
* [Third Party Data](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Third-Party-Data)
