## Applies to
Digital Workplace 3.3.0.0 and later

## Overview
In this	page we will go through examples of using the Digital Workplace widget framework to build a Custom Widget. A Custom Widget is needed when we want to utilize data that is not stored within a SharePoint list on your Digital Workplace site. When building a Custom Widget you will need to create the following elements:

* The Widget Definition
* The Widget Instance
* The View Template

# TBD - Name of Custom Search Widget Example

## Screenshot
<insert image here>

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Step 2, rest TBD

## Widget Definition - Needed? GenericSearchListWidget Def already exists
```Javascript

```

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
![image 2](https://akumina.azureedge.net/wiki/training/images/custom_widget/image2.png)

### WidgetName
HelloWorld

### WidgetClass
Akumina.AddIn.HelloWorldWidget

### WidgetProperties

##### Property Name
Test

##### Property Value
default

##### Property Type
Text

### WidgetViews

####View 1

##### View Name
View 1

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/helloworld1.html

#### View 2

##### View Name
View 2

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/helloworld2.html

## Widget Manager - Widget Instance
Most of the fields here will be auto generated
![image 3](https://akumina.azureedge.net/wiki/training/images/custom_widget/image3.png)

### Title
Instance 1

### WidgetOptions

#### View 1

##### Display View
Checked

##### Selected View
Selected

#### View 2

##### Display View
Checked

## Widget Manager - Widget Snippet
![image 4](https://akumina.azureedge.net/wiki/training/images/custom_widget/image4.png)

## Widget Manager - Change the View
In your Digital Workplace Site, click on the Akumina Icon in the Rail, click on the pencil, then click on your HelloWorldWidget to bring up the Widget Manager. Change the View to View 2. Click Update.
![image 5](https://akumina.azureedge.net/wiki/training/images/custom_widget/image5.png)
![image 6](https://akumina.azureedge.net/wiki/training/images/custom_widget/image6.png)

## Adding to the Dashboard

### How to Deploy
1. In the Management Apps Tab of InterChange, click on the Dashboard Widget Manager. Then click Add New. Add the instance of the HelloWorldWidget we just created. Use the Dashboard Widget Manager for reference. Click Save & Exit
2. Navigate to the Dashboard.aspx page of your site. Click Customize, check HelloWorldDashboard. Click Save
3. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
4. Refresh the page. You will see your Hello World Widget

### Dashboard Widget Manager
![image 7](https://akumina.azureedge.net/wiki/training/images/custom_widget/image7.png)

#### Title
HelloWorldDashboard

#### Widget Instance
Instance 1

#### IsEnabled
Checked

### Screenshots
![image 8](https://akumina.azureedge.net/wiki/training/images/custom_widget/image8.png)
![image 9](https://akumina.azureedge.net/wiki/training/images/custom_widget/image9.png)




