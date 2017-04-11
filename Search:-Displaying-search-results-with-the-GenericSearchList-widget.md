## Applies to
Digital Workplace 3.4.0.0 and later

## Overview
TBD - Review GenerSearchListWidget
In this document we will go through an example of using the Generic Search List Widget (GLC) to display search results. The widget utilizes data that is stored inside the SharePoint search, which comes from SharePoint lists on your Digital Workplace site. The Widget Definition is already predefined within our framework so the only elements you will need to create are:
* The SharePoint List, which stores the data
* The Callback, which retrieves the data
* The Template, which displays the data

## Screenshot
<insert image here>

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Step 2, rest TBD


## Template

#### CustomResults.html
```html

<div class="large-3 medium-3 small-12 columns ak-side-col">
    <div class="ak-interAction">
        <div class="ak-event-list ak-module">
            
            {{#HasRefiners}}
            {{#Refiners}}
            <div>
                <div><strong>{{Label}}</strong></div>
                <hr />
                <ul>
                    {{#Entries}}
                    {{#results}}
                    <li {{#Selected}} style="background-color:lightgray;" {{/Selected}}>
                        <a class="ak-search-refiner" href="#" data-value="{{RefinementValue}}" data-token="{{RefinementToken}}" data-name="{{./Name}}">{{RefinementName}}</a>
                    </li>
                    {{/results}}
                    {{/Entries}}
                </ul>
            </div>
            {{/Refiners}}
            {{/HasRefiners}}
            {{^HasRefiners}}
            <div>
                <div><strong>No Refiners</strong></div>
            </div>
            {{/HasRefiners}}
		</div>
	</div>
</div>


<div class="large-9 medium-9 small-12 columns columns-no-padding ak-main-col">
    <div class="ak-interAction">
        <div class="ak-event-list ak-module">
            <h4 class="ak-module-header">{{WebPartTitle}}</h4>
            <ul>
                {{#HasItems}}
                {{#Items}}
                <li>
                    <span class="ak-events-date">
                        <!--<span class="ak-events-month">&#160;</span>-->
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
    </div>
</div>

<script>
	function OpenProperties(el){
		$(el).parent().siblings('.ak-events-properties').slideToggle('slow');
	}

</script>

```

## Widget Manager - Widget Definition
As this is a Generic Search List Widget we will be editing the GenericSearchList widget within the Widget Manager
<insert image here>
We will only be adding our new view to the WidgetViews section
<insert image here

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

## See Also
* [Search: Digital Workplace strategy](https://github.com/akumina/AkuminaTraining/wiki/Search:-Digital-Workplace-strategy)