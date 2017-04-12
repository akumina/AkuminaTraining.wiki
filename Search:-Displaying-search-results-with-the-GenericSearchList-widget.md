## Applies to
Digital Workplace 3.4.0.0 and later

## Overview
In this document we will go through an example of using the Generic Search List Widget (GLC) to display search results. The widget utilizes data that is stored inside the SharePoint search index. The Widget Definition is already predefined within our framework so the only elements you will need to set and/or create are:
* The query, which defines what data comes back
* The template, which displays the data

## Screenshot
![DocumentSearch](https://akumina.azureedge.net/wiki/training/images/search/DocumentSearch.png)

## How to Deploy
1. Download digitalworkplace.custom.js from the "/Style Library/DigitalWorkplace/JS" folder within SharePoint
3. Paste the Callback within digitalworkplace.custom.js
4. Upload the updated digitalworkplace.custom.js to the "/Style Library/DigitalWorkplace/JS" folder within SharePoint
5. In the Management Apps tab of Interchange, click on the View Manager. Click "Add New". In the left pane navigate to 
"/DigitalWorkplace/Content/Templates/Search/" for the folder path. Click "Choose File", navigate to your custom template (DocumentsSearch.html). Click "Save".
6. In the Management Apps tab of Interchange, click on the Widget Manager app. Then in the list of Widgets find the GenericSearchList widget. Click **Edit**. Add the newly added template to the WidgetViews field. Refer to the values in the Widget Manager – Widget Definition section 
7. In the Manage Widgets window, find the GenericSearchList widget and click its **View Widget Definitions** button. Then click on **Add New**. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click **Save & Exit**
8. Copy the Widget Snippet of your Widget Instance.
9. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
10. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking **Refresh All Cache**
11. Refresh the page. You will see your document search displayed.


## Template

#### CustomResults.html
```html

<div class="ak-event-list ak-module">
	<ul>
		{{#HasItems}}
		{{#Items}}
		<li>
			<span class="ak-events-date">
				<span class="ak-events-day">
					<img src="{{{Image}}}" alt="{{{Title}}}" style="padding-top: 10px;">
				</span>
			</span>
			<h5 class="ak-events-title"><a href="{{Url}}">{{Title}}</a></h5>
			<p class="ak-events-description">{{Created}}</p>
			<p class="ak-events-description">{{{Summary}}}</p>
			<p class="ak-events-description"><a href="{{Url}}" style="color: #338200;">{{Url}}</a></p>
		</li>
		{{/Items}}
		{{/HasItems}}
		{{^HasItems}}
		<li>
			<div><strong>No Results</strong></div>
		</li>
		{{/HasItems}}
	</ul>
</div>


```

## Widget Manager - Widget Definition
As this is a Generic Search List Widget we will be editing the GenericSearchList widget within the Widget Manager.

IMAGE: GenericSearchList entry - edit highlighted.png

We will only be adding our new view to the WidgetViews section

IMAGE: GenericSearchList edit - views.png

### Widget View
| View Name     | Relative Template Url                                                       |
| ------------- |-----------------------------------------------------------------------------|
| DocumentSearch|/Style Library/DigitalWorkplace/Content/Templates/Search/DocumentSearch.html |

## Widget Manager - Widget Instance
IMAGE: GenericSearchList instance.png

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

## See Also
* [Search: Digital Workplace strategy](https://github.com/akumina/AkuminaTraining/wiki/Search:-Digital-Workplace-strategy)