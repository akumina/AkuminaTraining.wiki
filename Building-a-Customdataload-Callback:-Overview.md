#Overview
In this document we will go through examples of using the Digital Workplace widget framework to build widgets using the Generic List Control (GLC) Customdataload callback type. The Customdataload callback type is a GLC callback that allows us to access the widget properties within the callback function. This allows us to customize how the GLC retrieves data, for example, retrieving data from multiple lists, lists on different sites, or even third party data. 
##Widget Manager
Widgets that use Customdataload callbacks are instances of the Generic List Control Widget. We can create an instance by finding the GenericList Control within the Widget Manager and clicking its “View Instances” button.
<insert image here>
This will take us to the Manage Widget Instance View. Here we will click "+ Add Widget Instance".
<insert image here>
In the WidgetProperties Panel, find the callbacktype property. Type in customdataload. Click “Save & Exit”. This widget instance is now configured to use the customdataload callback.
<insert image here>

###dataloadproperties
Within the WidgetProperties Panel there is a property called dataloadproperties. Here we can define custom properties to pass to our customdataload callback. This is crucial in customizing the data retrieval of the callback. Custom properties and their respective values should be defined in the following fashion:
```html
{‘<PropertyName1>’:’<Value>’,’<PropertyName2>’:’<Value>’,…,‘<PropertyNameX>’:’<Value>’}
```