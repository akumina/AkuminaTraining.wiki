## Applies to
Akumina Foundation 3.3.0.0 and later

## Overview
The Akumina People Directory Widget is shipped to display the following attributes
* GivenName
* LastName
* Title
* Department
* OfficeLocation
* WorkPhone
* Email
However, it can easily tailored to display additional user attributes. In we will following document we will display the  **aboutme** within the People Directory Widget View.

## Displaying AboutMe Property

### Validate Data
First, we will need to ensure the **aboutme** attribute must exist within the user tags inside of the **aadusers.xml** file.

<insert image of aadusers.xml here>

### Edit View
We will need to edit the view to include the **aboutme** property that we want to be displayed. Fortunately, the property is easily incorporated into the view by simply referring to the property name as it appears in the aadusers.xml surrounded by handlebars, as shown below.
```html
{{aboutme}}
```

In this example we will need to create a new view based off of the existing People Directory view and paste the following lines within.
```html
{{#if aboutme}}<p class="ia-profile-dept">About Me:  {{aboutme}}</p>{{/if}}
```

```html
<!--{ {#if aboutme} }--><p class="ia-profile-fax"><span class="ia-label">About Me:</span><span class="ia-data">{ {aboutme} }</span></p><!--{ {/if} }-->
```

## Additional Articles
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Overview)
* [Custom Data Source](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Creating-a-Custom-Data-Source)
* [Custom User Processor](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor)