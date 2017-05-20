**THE INFORMATION IN THIS ARTICLE IS OBSOLETE AS OF 3.4.0.0**
## Applies to
Digital Workplace 3.3.0.0

## Overview
We will create a custom step that retrieves the login name of the user as well as a custom step that stores data in a custom property within the UserContext. We will chain these steps.

## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint 
2. Paste the Code within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. Navigate to a page on your Akumina Foundation site
5. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
6. Refresh the page. The alert should fire. Inspect the page and enter Akumina.Digispace.UserContext.MyCustomProperty into the console to view your property

## Code
```javascript
var AdditionalSteps = AdditionalSteps || {
}

if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {

    AdditionalSteps.MoreSteps = {

        Init: function () {

            console.log('AdditionalSteps.MoreSteps.Init');

            Akumina.Digispace.Loader.AddStepsAfter("Initializing Rail", [{ name: "Access User Context", callback: AccessUserContext }]);
			Akumina.Digispace.Loader.AddStepsAfter("Access User Context", [{ name: "Add My Data To User Context", callback: AddMyDataToUserContext }]);
		}       
    }
}

function AccessUserContext() {
	//Grab LoginName
	var loginName = Akumina.Digispace.UserContext.LoginName;
	
	//Display LoginName
	alert ("Login Name: " + loginName);
	
	//Move on to next step
	Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');

}
function AddMyDataToUserContext() {
    //stuff custom data into Digispace usercontext
    Akumina.Digispace.UserContext.MyCustomProperty = "Custom Value";
	
	//Move on to next step
    Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');

}
```
## Result
![image 2](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/image2.png)

After the site is deployed. Inspect the page and enter **Akumina.Digispace.UserContext.MyCustomProperty** into the console
![image 3](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/image3.png)

## References
To learn how to customize the Page Life Cycle using the Akumina Framework see the following articles:
* [Core Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Core-Steps)
* [Akumina Foundation Site Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Digital-Workplace-Shipped-Site-Steps)
* [Execution Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)
* [Adding Custom Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)
* [Hello World Step](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Hello-World-Step)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Overview)
* [Accessing a List](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-a-List)
* [Appending Additional Markup during the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)