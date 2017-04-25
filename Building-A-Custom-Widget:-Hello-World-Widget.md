# Hello World Widget

## Screenshot
![image 1](https://akumina.azureedge.net/wiki/training/images/custom_widget/image1.png)

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Paste the Widget Definition within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. In the Management Apps tab of AppManager, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (helloworld1.html). Click “Save”. Repeat for helloworld2.html.
5. In the Management Apps tab of AppManager, click on the Widget Manager app. Then click on Add Widget. Create your widget with the values in the Widget Manager – Widget Definition section. Click Save & Exit
6. In the Manage Widgets window, find HelloWorld and click its ‘View Widget Definitions’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
7. Copy the Widget Snippet of your Widget Instance.
8. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
9. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
10. Refresh the page. You will see your Hello World Widget

## Widget Definition
```Javascript

if ((typeof Akumina.AddIn.HelloWorldWidget) === 'undefined') {
    Akumina.AddIn.HelloWorldWidget = function () {
        var _cur = this;
        this.GetPropertyValue = function (requestIn, key, defaultValue) {
            var propertyValue = "";
            for (var prop in requestIn) {
                if (key.toLowerCase() == prop.toLowerCase()) {
                    propertyValue = requestIn[prop];
                    break;
                }
            }
            return (propertyValue == undefined || propertyValue.toString().trim() == "") ? defaultValue : propertyValue;
        };
        this.SetDefaultsProperties = function (requestIn) {
            var requestOut = requestIn
            requestOut.SenderId = _cur.GetPropertyValue(requestIn, "id", "");
            requestOut.DisplayTemplateUrl = _cur.GetPropertyValue(requestIn,
            "displaytemplateurl", "");
            requestOut.Test = _cur.GetPropertyValue(requestIn, "test", "");
            return requestOut;
        };
        //"Init" is the main function called from the framework, everything else is specific to this widget
        this.Init = function (HelloWorldRequest) {
            _cur.HelloWorldRequest = _cur.SetDefaultsProperties(HelloWorldRequest);
            _cur.HelloWorldRequest.EditMode = Akumina.AddIn.Utilities.getEditMode();
            //Widget Framework
            var widgetName = "HelloWorld";
            Akumina.Digispace.WidgetPropertyViews.AddViewForProperty(widgetName,"DisplayTemplateUrl", "TemplatePicker");
           
           _cur.Prerender();
        };
        this.Prerender = function () {
            var targetDiv = this.HelloWorldRequest.SenderId;
            $("#" + targetDiv).html(Akumina.Digispace.ConfigurationContext.LoadingTemplateHtml);
            //subscribe to loader completed event, this is fired at the end of the DWP page lifecycle
            Akumina.Digispace.AppPart.Eventing.Subscribe('/loader/completed/', _cur.Render);
            //subscribe to refresh event, called by Widget Manager on DWP
            Akumina.Digispace.AppPart.Eventing.Subscribe('/widget/updated/', _cur.RefreshWidget);
        };
        this.Render = function () {
            var data = {}
            data.Test = _cur.HelloWorldRequest.Test;
            if (!_cur.HelloWorldRequest.EditMode) {
                _cur.BindTemplate(_cur.HelloWorldRequest.DisplayTemplateUrl, data, _cur.HelloWorldRequest.SenderId);
            }
        };
        this.RefreshWidget = function (newProps) {
            if (newProps["id"] == _cur.HelloWorldRequest.SenderId) {
                _cur.HelloWorldRequest = _cur.SetDefaultsProperties(newProps);
                _cur.Render();
            }
        };
        this.BindTemplate = function (templateUri, data, targetDiv) {
            new Akumina.Digispace.AppPart.Data().Templates.ParseTemplate(templateUri, data).done(function (html) {
                $("#" + targetDiv).html(html);
            });
        };
    }
}

```
### if ((typeofAkumina.AddIn.HelloWorldWidget) === 'undefined')
We define the widget name with this line. Naming will follow the convention of **Akumina.AddIn**.<WidgetName>

### this.GetPropertyValue
Helper method to get properties

### this.SetDefaultProperties
We set the default values to properties if nothing is passed in for them.

### this.Init
this.Init calls the functions to render the widget. We also specify the widget name that we will use for the Widget Class step and we subscribe the widget to the Template Picker.

### this.Prerender
this.Prerender defines what will show while the widget is rendering. We use subscriptions to call the this.Render function when loading is complete and this.RefreshWidget when the widget is updated.

### this.Render
this.Render gets the data and the template

### this.RefreshWidget
this.RefreshWidget resets the properties and calls this.Render

## Templates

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
In your Akumina Foundation Site, click on the Akumina Icon in the Rail, click on the pencil, then click on your HelloWorldWidget to bring up the Widget Manager. Change the View to View 2. Click Update.
![image 5](https://akumina.azureedge.net/wiki/training/images/custom_widget/image5.png)
![image 6](https://akumina.azureedge.net/wiki/training/images/custom_widget/image6.png)

## Adding to the Dashboard

### How to Deploy
1. In the Management Apps Tab of AppManager, click on the Dashboard Widget Manager. Then click Add New. Add the instance of the HelloWorldWidget we just created. Use the Dashboard Widget Manager for reference. Click Save & Exit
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

## References
For more info on Custom Widgets see the following articles
* [Flickr Image Library](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Flickr-Image-Library)
* [Stock Ticker Widget](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Stock-Ticker-Widget)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Building-a-Custom-Widget:-Overview)


