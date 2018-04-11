## Overview
With the arrival of AppManager 4.0.0.0 features to allow developers to share widgets across different Site Collections are now available. The **Widget Store** is a portal on the AppManager that allows Akumina and Partners to make available new widgets for use on sites using the Akumina Framework. The **Widget Import-Export** Feature allows developers to export and import widgets within AppManager. When exporting a widget, a Widget Package **.zip** file is created. This file can be imported to the Widget Store on any AppManager with version 4.0.0.0 or higher and contains the following information about a widget.
* Widget Definition Properties (defined as json)
* Widget Instances built with the Widget Definition (defined as json)
* Widget Definition javascript
* All Views associated with the Widget
* CSS associated with the Widget

## Installing a Widget from the Widget Store
This is a simple process.
1. In the Management Apps tab of AppManager, click on the Widget Manager. In the Manage Widgets window, click **Widget Store**.
2. Find the Widget you want to add to your site. Click **Install**.

![Widget Store](https://akumina.azureedge.net/wiki/training/images/4.0.0.0/widget_store.png)

3. Navigate back to the Manage Widgets window. Your Widget will be installed there.

## Exporting a Widget
For the sake of example, we will export the custom **HelloWorldWidget** defined in this [article](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Hello-World-Widget). The same process also works with any widget defined within the Widget Manager

### How to Export
1. Copy the (Widget Definition)[https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Hello-World-Widget#widget-definition] from your digitalworkplace.custom.js into a new file within a text editor. Save this file as **HelloWorldWidget.js**.
2. Upload **HelloWorldWidget.js**to the **/Style Library/DigitalWorkPlace/JS/widgets/** directory.
3. Create a new file within a text editor. Save this file as **HelloWorldWidget.css**.
4. Upload **HelloWorldWidget.css** to the **/Style Library/DigitalWorkPlace/CSS/** directory.
5. In the Management Apps tab of AppManager, click on the Widget Manager. In the Manage Widgets window, find **HelloWorld** and click the **Edit** button. Ensure the WidgetJS and WidgetCSS fields have the values defined in the **Properties specific for Export** section. Click **Export Widget**.
6. In the following **Export Widget** Pop Up, click **Download**. A zip file will be downloaded.


### Properties specific for Export
Within the **Edit Widget** view the **WidgetJS** and **WidgetCSS** classes will be found at the bottom of the view. These currently require JSON objects detailing the **Name** and **WidgetFileUrl** of associated javscript and css files.
![widget export properties](https://akumina.azureedge.net/wiki/training/images/4.0.0.0/export_properties.png)

#### WidgetJS
[{ "Name": "HelloWorldJS", "WidgetFileUrl": "/Style%20Library/DigitalWorkPlace/JS/widgets/HelloWorldWidget.js"}]
#### WidgetCSS
[{ "Name": "HelloWorldCSS", "WidgetFileUrl": "/Style%20Library/DigitalWorkPlace/CSS/HelloWorldWidget.css"}]

### Exporting Specific Widget Instances
When a Widget is exported all of its instances are are encoded in the Widget Instances JSON attached to the package. However, the Widget Export feature also supports exporting a widget with a subset of the Widget Instances. To do so, follow the steps below.
1. Go through steps 1-5 of the **How to Export** section.
2. In the Manage Widgets window, find HelloWorld and click its **View Instances** button. Click **+ Export Selected Widget Instances**. A zip file will be downloaded.
![export selected instances](https://akumina.azureedge.net/wiki/training/images/4.0.0.0/export_selected_instances.png)

## Importing a Widget
In this example we will import the Widget exported in the previous section.

### How to Import
1. In the Management Apps tab of AppManager, click on the View Manager. Click **+ Import Widget**.
2. Click **Choose File**. Choose the **HelloWorld.zip** file created earlier. Click **Import Zip**.
3. Navigate back to the **Manage Widgets** view. Your **HelloWorld** widget will be installed as a widget. If you click on its **View Instances** button you will find the Widget Instances imported as well.

## References
* [http://akumina.com/learningcenter/Content/WG/AKWidgetsImp_Exp.htm#TheAkuminaWidgetStorePreview](http://akumina.com/learningcenter/Content/WG/AKWidgetsImp_Exp.htm#TheAkuminaWidgetStorePreview)