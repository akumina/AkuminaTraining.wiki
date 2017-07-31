## Applies to
Akumina Foundation 3.3.0.0 and later

## Overview
The Akumina People Directory Widget is shipped to display the following attributes
* givenname
* surname
* jobtitle
* department
* officelocation
* usageLocation
* businessphones
* mobilephone
* facsimiletelephonenumber
* mail

However, it can easily tailored to display additional user attributes. In we will following document we will display the  **aboutme** within the People Directory Widget View.

## Displaying AboutMe Property

### Screenshot
![grid view](https://akumina.azureedge.net/wiki/training/images/people_sync/aboutme-tile.png)
![popup view](https://akumina.azureedge.net/wiki/training/images/people_sync/aboutme-popup.png)

### Validate Data
First, we will need to ensure the **aboutme** attribute must exist within the user tags inside of the **aadusers.xml** file.

![aadusers.xml](https://akumina.azureedge.net/wiki/training/images/people_sync/aboutme-xml1.png)

### Edit View
We will need to edit the view to include the **aboutme** property that we want to be displayed. Fortunately, the property is easily incorporated into the view by simply referring to the property name as it appears in the aadusers.xml surrounded by handlebars, as shown below.
```html
{{aboutme}}
```

In this example we will need to create a new view based off of the existing People Directory view and paste the following lines within.
```html
{{#if aboutme}}<p class="ia-profile-dept">About Me:  {{aboutme}}</p>{{/if}}
```
The above line will be inserted twice, within the two **ia-people-results-grid** lists in the view

![grid view](https://akumina.azureedge.net/wiki/training/images/people_sync/aboutme-grid-view.png)

```html
<!--{ {#if aboutme} }--><p class="ia-profile-fax"><span class="ia-label">About Me:</span><span class="ia-data">{ {aboutme} }</span></p><!--{ {/if} }-->
```
The above line will be inserted within the **template-userpopup** script tag

![popup view](https://akumina.azureedge.net/wiki/training/images/people_sync/aboutme-popup-view.png)

## Deploying
Follow the steps below to Deploy the solution

### Validate Data
1. Navigate to your **[aadusers.xml](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Overview#aadusersxml)** file. Edit it with a text editor.
2. If the **aboutme** property does not exist within any user tags, just manually add it via the text editor so the example will work for the user that has it.

### Edit the Widget View
1. Download the **/Style Library/DigitalWorkPlace/Content/Templates/PeopleDirectory/Default.html** file.
2. Copy the file as **custom-default.html**.
3. In the Management Apps tab of Interchange, click on the View Manager. Click ""Add New". In the left pane navigate to **/DigitalWorkplace/Content/Templates/PeopleDirectory" for the folder path. Click **Choose File**, navigate to your custom template (custom-default.html). Click "Save".

### Edit the Directory widget properties
1. In the Management Apps tab of Interchange, click on the Widget Manager app. In the Manage Widgets window, find the PeopleDirectory and click its 'Edit' button. Add the view created in the previous section to the widget's views. Click "Save & Exit" button.
2. In the Manage Widgets window, find PeopleDirectory and click its "View Instances" button. Then click on "Edit" for the only item there, which should be the default. In the "WidgetOptions" section, select the new view as the display and the selected view. Click "Save & Exit".

## Additional Articles
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Overview)
* [Custom Data Source](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Creating-a-Custom-Data-Source)
* [Custom User Processor](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor)
* [Advanced PeopleDirectory View Customization](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Add-Org-Chart-to-the-directory-control)