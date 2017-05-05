## Applies to
Akumina Foundation

## Overview
When we create views within the Akumina Framework, we need to leverage [Handlebars](http://handlebarsjs.com/) to incorporate tokens that are accessible to our Widget Definitions. Within the Akumina Framework, only the handlebars icons need be concerned. We automatically compile the template within the Akumina Widget Framework. Below are common use cases for Handlebars within Akumina Widget Templates.

### View Icon

```html
<div class="myClass">
	<h1>{{Title}}</h1>
</div>
```

### If-Else Statement
```html
<div class="myClass">
	{{#if HasTitle}}
	<h1>{{Title}}</h1>
	{{else}}
	<h3>No Title</h3>
	{{/if}}
</div>
```
### Loop
```html
<div class="myClass">
	{{#Items}}
	<div class="myItem">
		<h1>{{Title}}</h1>
	</div>
	{{/Items}}
</div>
```

### HTML Escaping
```html
<div class="myClass">
	<h1>{{{Title}}}</h1>
</div>
```