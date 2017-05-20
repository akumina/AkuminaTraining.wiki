**THE INFORMATION IN THIS ARTICLE IS OBSOLETE AS OF 3.4.0.0**
## Applies to
Digital Workplace 3.3.0.0

# Hello World Custom Step
We will create a custom function and add it as a custom step. When the Page Life Cycle reaches the step the alert will fire.

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Paste the Code within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. Navigate to a page on your Digital Workplace site
5. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
6. Refresh the page. The alert should fire.

## Code
```javascript
var AdditionalSteps = AdditionalSteps || {
}
if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
    AdditionalSteps.MoreSteps = {

        Init: function () {
            console.log('AdditionalSteps.MoreSteps.Init');
            Akumina.Digispace.Loader.AddStepsAfter("Auto Clear Local Cache", [{ name: "Hello World Step", callback: HelloWorld }]);
        }
    }
}

function HelloWorld() {
    alert("Hello World");
    Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
}
```
## Result
![image 1](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/image1.png)

## References
To learn how to customize the Page Life Cycle using the Akumina Framework see the following articles:
* [Appending Additional Markup](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Appending-Additional-Markup)
* [Adding Custom Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)
* [Execution Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)
* [Accessing UserContext](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-UserContext)
* [Core Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Core-Steps)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Overview)
* [Accessing a List](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-a-List)
* [Akumina Foundation Shipped Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Akumina-Foundation-Shipped-Site-Steps)