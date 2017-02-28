Welcome to the AkuminaTraining wiki!


`if ((typeof Akumina.AddIn.HelloWorldWidget) === 'undefined') {
     Akumina.AddIn.HelloWorldWidget = function () {
     var _cur = this;
     this.GetPropertyValue = function (requestIn, key, defaultValue) {
        var propertyValue = "";
        for (var prop in requestIn)
        {
         if (key.toLowerCase() == prop.toLowerCase()) {
            propertyValue = requestIn[prop];
            break;
         }

}
return (propertyValue == undefined || propertyValue.toString().trim()
== "") ? defaultValue : propertyValue;
};
this.SetDefaultsProperties = function (requestIn) {
var requestOut = requestIn
requestOut.SenderId = _cur.GetPropertyValue(requestIn, "id", "");
requestOut.DisplayTemplateUrl = _cur.GetPropertyValue(requestIn,
"displaytemplateurl", "");
requestOut.Test = _cur.GetPropertyValue(requestIn, "test", "");
return requestOut;
};
 this.Init = function (HelloWorldRequest) {
 _cur.appWebUrl =
decodeURIComponent(Akumina.AddIn.Utilities.getQueryStringParameter("SPAppWebUrl", ""));
 _cur.hostUrl =
decodeURIComponent(Akumina.AddIn.Utilities.getQueryStringParameter("SPHostUrl", ""));
 _cur.HelloWorldRequest = _cur.SetDefaultsProperties(HelloWorldRequest);
 _cur.HelloWorldRequest.EditMode = Akumina.AddIn.Utilities.getEditMode();
//Widget Framework
var widgetName = "HelloWorld";
Akumina.Digispace.WidgetPropertyViews.AddViewForProperty(widgetName,
"DisplayTemplateUrl", "TemplatePicker");
 _cur.Prerender();
 };
 this.Prerender = function () {
var targetDiv = this.HelloWorldRequest.SenderId;
$("#" +
targetDiv).html(Akumina.Digispace.ConfigurationContext.LoadingTemplateHtml);
 Akumina.Digispace.AppPart.Eventing.Subscribe('/loader/completed/',
_cur.Render);
Akumina.Digispace.AppPart.Eventing.Subscribe('/widget/updated/',
_cur.RefreshWidget);
 };`
