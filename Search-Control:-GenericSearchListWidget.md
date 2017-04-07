## Applies to
Digital Workplace 3.4.0.0 and later

## Overview
TBD - Review GenerSearchListWidget

# TBD - Name of Custom Search Widget Example

## Screenshot
<insert image here>

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Step 2, rest TBD


## Template

#### helloworld1.html
```html
<div class="interAction">
  <h1 style="color:green;">View 1!!! - This is the coolest view: {{Test}}</h1>
</div>
```

#### helloworld2.html
```html
<div class="interAction">
   <h1 style="color:red;">View 2: This is the view 2! {{Test}}</h1>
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



