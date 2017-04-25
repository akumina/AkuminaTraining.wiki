## Applies to
Akumina Foundation 3.3.0.0 and later

## Walkthrough
Below we'll step through adding a new Rail Icon. Before adding a new Icon via the Rail Manager we will need to create a custom View and Callback for it.

### View
Create a new View called **RailHelloWorldTemplate.html**. Using the [View Manager](link), upload it to DigitalWorkPlace/Content/Templates/Rail/
```html
<h1>Hello World!!!</h1>
<p>
{{MyContent}}
</p>
```
### Callback
Download digitalworkplace.custom.js from **/Style Library/DigitalWorkplace/JS/** in SharePoint. Paste the function below within the file.
```js
function helloWorldCallback(item) {
	var def = $.Deferred();
	var title = $(item).find('span.ak-nav-title').text();
	var railItemModel = {
		"Header": title, 
		"MyContent": "Hello World Rail Item Content", 
		"Footer":{ Text:"Hello World Footer", Link:"#"}
	};
	def.resolve(railItemModel);
	return def;
}
```
Upload the newly modified digitalworkplace.custom.js file to **/Style Library/DigitalWorkplace/JS/**
### Rail Manager
In AppManager, Go to the Management Apps Tab and click **Rail Manager**

![rail 9](https://akumina.azureedge.net/wiki/training/images/theme/rail9.png)

Click **Add New** button and fill in the details for the Rail Item

![rail 10](https://akumina.azureedge.net/wiki/training/images/theme/rail10.png)

![rail 11](https://akumina.azureedge.net/wiki/training/images/theme/rail11.png)

### Result
Navigate back to your Digital Workplace Site. Refresh the Cache and refresh your browser. You new Rail Icon will appear.

![rail 12](https://akumina.azureedge.net/wiki/training/images/theme/rail12.png)

## References
See the following articles for more details on Theming:
* [Changing the Theme](https://github.com/akumina/AkuminaTraining/wiki/Theme:-Changing-the-Theme-of-an-Akumina-Foundation-Site)
* [Customizing Rail Icons](https://github.com/akumina/AkuminaTraining/wiki/Theme:-Customizing-Rail-Icons)
* [Modifying a Theme](https://github.com/akumina/AkuminaTraining/wiki/Theme:-Modifying-an-Akumina-Foundation-Theme)
