## Applies to
Akumina 3.4.0.0 and later

## Introduction

This article explains how to display the currently logged in user's display name and avatar, using the UserContext object.

![Username and Avatar](https://akuminadownloads.blob.core.windows.net/wiki/training/images/UserNameAndAvatar/UsernameAndAvatar.png)

## Pre conditions

You will need a container to display the user name and the user image. Generally these will be div elements, but the img element may be used for the user image as well. Both elements must possess unique class attributes

For example:

    <div class="userNameDisplay"></div>
    <div class="userImageDisplay"></div>

or

    <div class="userNameDisplay"></div>
    <img class="userImageDisplay" src=""/>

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
			var steps = [];
			steps.push({ stepName: "Initializing Rail", additionalSteps: [{ name: "Access User Context", callback: AccessUserContext}] });
			steps.push({ stepName: "Access User Context", additionalSteps: [{ name: "Add My Data To User Context", callback: AddMyDataToUserContext}] });
            return steps;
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

![Username and Avatar](https://akuminadownloads.blob.core.windows.net/wiki/training/images/UserNameAndAvatar/UsernameAndAvatar.png)

The current user's display name and avatar are displayed on the page.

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