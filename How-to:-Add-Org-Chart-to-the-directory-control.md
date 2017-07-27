# How to: Add Org Chart to the directory control

# Table of Contents
1. [Introduction](#introduction)
2. [Validate Data](#validate-data)
3. [Edit View](#edit-view)
3. [Edit Javascript](#edit-javascript)
4. [Deploying](#deploying)

![Profile card org chart](https://akumina.azureedge.net/wiki/training/images/custom_widget/profile-card-orgchart.png)

## Introduction

**Version: Akumina Foundation 3.3.0.0+**

The Akumina People Directory widget is very flexible and can be extended in anumber of ways. In our example we would like to add in an organization chart based on the user's direct reports.

NOTE: validate the data exists.

## Validate Data

Below is the

![Validate Data](https://akumina.azureedge.net/wiki/training/images/custom_widget/data-direct-reports.png)

## Edit View

It is necessary to edit the people directory display.

##Edit Javascript

TBD

## View Markup

TBD

```HTML
<hr/>
```

## Deploying

Follow the steps below to Deploy the solution

### Adding the JavaScript
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Paste the javascript code above within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint

### Edit the Widget View
1. Download the /Style Library/DigitalWorkPlace/Content/Templates/PeopleDirectory/Default.html file.
2. Copy the file as **custom-default.html**.
2. In the Management Apps tab of Interchange, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/PeopleDirectory” for the folder path. Click “Choose File”, navigate to your custom template (custom-default.html). Click “Save”.

### Edit the Directory widget properties
1. In the Management Apps tab of Interchange, click on the Widget Manager app. In the Manage Widgets window, find PeopleDirectory and click its ‘Edit’ button. Add the view created in the previous section to the widget's views. Click Save & Exit button.
2. In the Manage Widgets window, find PeopleDirectory and click its ‘View Instances’ button. Then click on ‘Edit’ for the only item there, which should be the default. In the "WidgetOptions" section, select the new view as the display and the selected view. Click Save & Exit





