## Overview
The Widget Store allows developers to export and import widgets within AppManager. When exporting a widget, a Widget Package **.zip** file is created. This file can be imported to the Widget Store on any AppManager with version 4.0.0.0 or higher and contains the following information about a widget.
* Widget Definition Properties (defined as json)
* Widget Instances built with the Widget Definition (defined as json)
* Widget Definition javascript
* All Views associated with the Widget
* CSS associated with the Widget

## Exporting a Widget
For the sake of example, we will export the custom **HelloWorldWidget** defined in this [article](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Hello-World-Widget). If you have not created this widget within your AppManager you may use any of the Out of the Box widgets.

### Properties specific for Export
Within the **Edit Widget** view the **WidgetJS** and **WidgetCSS** classes will be found at the bottom of the view. These currently require JSON objects detailing the **Name** and **WidgetFileUrl** of associated javscript and css files.
<insert image of widget manager>
#### WidgetJS
[{ "Name": "HelloWorldJS", "WidgetFileUrl": "/Style%20Library/DigitalWorkPlace/JS/widgets/HelloWorldWidget.js"}]
#### WidgetCSS
[{ "Name": "HelloWorldCSS", "WidgetFileUrl": "/Style%20Library/DigitalWorkPlace/CSS/HelloWorldWidget.css"}]

### Exporting Specific Widget Instances
In the case that you do not want to 

## Importing a Widget