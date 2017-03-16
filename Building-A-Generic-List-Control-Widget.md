# Overview
In this document we will go through an example of using the Digital Workplace widget framework to build a Generic List Widget (GLC). A GLC is a widget that will utilized data that is stored within a SharePoint list on your Digital Workplace site. The Widget Definitions is already predefined within our framework so the only elements you will need to create are:
* The SharePoint List, which stores the data
* The Callback, which retrieves the data
* The Template, which displays the data

# GLC - List Items

## Screenshot
![image 1](https://akumina.azureedge.net/wiki/training/images/glc/image1.png)

## How to Deploy
1. Create the Sample_AK list within your Digital Workplace site. The Sample_AK list will need an additional text field called ‘Value’
2. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
3. Paste the Callback within digitalworkplace.custom.js
4. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
5. In the Management Apps tab of Interchange, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (ListItems.html). Click “Save”. Repeat for ListItems2.html.
6. In the Management Apps tab of Interchange, click on the Widget Manager app. Then in the list of Widgets find the GenericList widget. Click Edit. Add our newly added templates to the WidgetViews field. Refer to the values in the Widget Manager – Widget Definition section 
7. In the Manage Widgets window, find the GenericList widget and click its ‘View Widget Definitions’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
8. Copy the Widget Snippet of your Widget Instance.
9. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
10. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
11. Refresh the page. You will see your GLC List Items Widget

## Sample_AK
Create a new custom list called ‘Sample_AK’. Add an additional column called ‘Value’ with the type ‘Single Line of Text’. Add the following values to the list.
![image 2](https://akumina.azureedge.net/wiki/training/images/glc/image2.png)

## Callback
```javascript
function ListItems(data) {    
    var itemList = {};
    itemList.Items = [];
    for (var i = 0; i < data.Items.length; i++) {
	
        itemList.Items.push({ Key: data.Items[i].Title, Value: data.Items[i].Value });
    }
    return itemList;
}
```
## Templates

### ListItems.html
```html
<div>   
    {{#if Items}}
    <table>
        <thead>
            <tr><th>Key</th><th>Value</th></tr>
        </thead>
        {{#Items}}
            <tr><td>{{Key}}</td><td>{{Value}}</td></tr>
        {{/Items}}
    </table> 
    {{else}}
        No Items available.
	{{/if}}
</div>
```
### ListItems2.html
```html
{{debug}}
<div>
	{{#if Items}}
	<ul>
		{{#Items}}
		<li><strong>Key:</strong> {{Key}}, <strong>Value:</strong> {{Value}}</li>
		{{/Items}}
	</ul>
	{{else}}
		<h2>No Items available</h2>
	{{/if}}
</div>
```
## Widget Manager - Widget Definition
As this is a GLC widget we will be editing the GenericList widget within the Widget Manager.
![image 3](https://akumina.azureedge.net/wiki/training/images/glc/image3.png)
We will only be adding our new views to the WidgetViews section
![image 4](https://akumina.azureedge.net/wiki/training/images/glc/image4.png)

### WidgetViews

#### ListItems-Table

##### View Name
ListItems-Table

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/ListItems.html

#### ListItems-List

##### View Name
ListItems-List

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/ListItems2.html

## Widget Manager - Widget Instance
![image 5](https://akumina.azureedge.net/wiki/training/images/glc/image5.png)
![image 6](https://akumina.azureedge.net/wiki/training/images/glc/image6.png)

### Title
ListItems1

### WidgetProperties
##### selectfields
Title,Value

##### listname
Sample_AK

##### callbackmethod
ListItems

### WidgetOptions

#### ListItems-Table

##### Display View
Checked

##### Selected View
Selected

#### ListItems-List

##### Display View
Checked

##### Selected View
Not Selected

## Widget Manager - Widget Snippet
![image 7](https://akumina.azureedge.net/wiki/training/images/glc/image7.png)

## Widget Manager - Changing the View
![image 8](https://akumina.azureedge.net/wiki/training/images/glc/image8.png)
![image 9](https://akumina.azureedge.net/wiki/training/images/glc/image9.png)

## Adding to the Dashboard
### How to Deploy
1. In the Management Apps Tab of InterChange, click on the Dashboard Widget Manager. Then Click Add New. Add the instance of the ListItems GLC we just created. Use the Dashboard Widget Manager for reference. Click Save & Exit
2. Navigate to the Dashboard.aspx page of your site. Click Customize, check ListItemsDashboard. Click Save.
3. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
4. Refresh the page. You will see your GLC List Items Widget

### Dashboard Widget Manager
![image 10](https://akumina.azureedge.net/wiki/training/images/glc/image10.png)

#### Title
ListItemsDashboard

#### Widget Instance
ListItems1

#### IsEnabled
Checked

### Screenshots
![image 11](https://akumina.azureedge.net/wiki/training/images/glc/image11.png)
![image 12](https://akumina.azureedge.net/wiki/training/images/glc/image12.png)
