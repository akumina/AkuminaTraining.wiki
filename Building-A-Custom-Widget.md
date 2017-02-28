## Overview

In this	document we will go through examples of	using the Digital Workplace widget framework to	build a	Custom	
Widget.	A Custom Widget	is needed when we want to utilize data	that is not stored within a SharePoint list on your	
Digital	Workplace site.	When building a	Custom Widget you will need to create the following elements:

* The Widget Definition
* The Widget Instance
* The View Template

# Hello World Widget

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

