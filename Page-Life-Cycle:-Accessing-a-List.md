**THE INFORMATION IN THIS ARTICLE IS OBSOLETE AS OF 3.4.0.0**
## Applies to
Digital Workplace 3.3.0.0

# Accessing a List
We will create a custom step that retrieves the first value in the Test_AK list.

## How to Deploy
1. Create a custom SharePoint list called “Test_AK”. No additional columns are required. Add one item.
2. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
3. Paste the Code within digitalworkplace.custom.js
4. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
5. Navigate to a page on your Akumina Foundation site
6. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
7. Refresh the page. The alert should fire.

## List
![image 4](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/image4.png)

## Code
```javascript
var AdditionalSteps = AdditionalSteps || {
}
if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {

    AdditionalSteps.MoreSteps = {

        Init: function () {
		console.log('AdditionalSteps.MoreSteps.Init');           
			Akumina.Digispace.Loader.AddStepsAfter("Debug Info", [{name: "Access a List", callback: RetrieveFromList }]);

        }
        
    }

}

function RetrieveFromList()
{
	var listName = "Test_AK";
	
	var request = {};
	request.listName = listName;
	request.selectFields = 'Title';
	request.rowLimit = 100;
	
	var spcaller = new Akumina.Digispace.Data.SharePoint();
	spcaller.GetList(request).then(function (data) {
		var request = data.request;
		var response = data.response;
		var listItems = response.listItems;
		
		var items = [];
		var listEnumerator = listItems.getEnumerator();
		var count = 0;
		while (listEnumerator.moveNext()){
			var listItem = listEnumerator.get_current();
			var title = listItem.get_item('Title');
			items.push({ title: title});
		}
		
		alert("Retrieved " + items[0].title + " from the list " + request.listName);
		Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
	
	}, function (error) {
		var args = error.args;
		alert ("Request failed. " + args.get_message() + "\n" + args.get_stackTrace());
		Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
	});
}
```
## Result
![image 5](https://akumina.azureedge.net/wiki/training/images/page_life_cycle/image5.png)

## References
To learn how to customize the Page Life Cycle using the Akumina Framework see the following articles:
* [Core Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Core-Steps)
* [Akumina Foundation Site Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Digital-Workplace-Shipped-Site-Steps)
* [Execution Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)
* [Adding Custom Steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)
* [Hello World Step](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Hello-World-Step)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Overview)
* [Accessing a Context within the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-UserContext)
* [Appending Additional Markup during the Page Life Cycle](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Adding-Custom-Steps)