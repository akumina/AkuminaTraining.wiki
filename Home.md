Welcome to the AkuminaTraining wiki!


```Javascript

if ((typeof Akumina.AddIn.HelloWorldWidget) === 'undefined') {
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
```