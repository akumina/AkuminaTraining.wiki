## Applies to
Digital Workplace 3.3.0.0 and later

## Walkthrough
### View
```html
<h1>Hello World!!!</h1>
<p>
{{MyContent}}
</p>
```
### Callback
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
### Rail Manager
In AppManager, Go to the Management Apps Tab and click **Rail Manager**
<insert image here>

Click **Add New** button and fill in the details for the Rail Item
<insert image here>

<insert image here>

### Result
Navigate back to your Digital Workplace Site. Refresh the Cache and refresh your browser. You new Rail Icon will appear.