## Applies to
Digital Workplace 3.3.0.0 and later

## What is a View?
A View an html file that is the front end of the [Akumina Widget Framework](https://github.com/akumina/AkuminaTraining/wiki/Akumina-Framework). View html files utilize **{{Mustache}}** to display values from Akumina Widgets. Understanding how to leverage the View Manager to upload your own views is crucial to developing custom solutions within the Akumina Widget Framework.

## View Manager
The View Manager App within Interchange allows users to easily manage and edit the markup of existing views. Views in the View Manager are available to be utilized by widgets.

To access the View Manager App we can find it within the Management Apps tab in Interchange.
<insert image here>

To edit a view is as simple as navigating to the its location within the folder tree in the left pane.
<insert image here>


It is a simple matter to upload a new custom view to the View Manager.

# Creating a Custom Template
## Template HTML
Within a text editor we will create a new file and paste the markup below within. 

```html
<div class="interAction">
  <h1 style="color:green;">This is my first view!!! Woooohoooo!!!! {{Test}}</h1>
</div>
```
Save the file as **MyFirstView.html**

## View Manager
### Uploading your View
Navigate to the View Manager App. Click **+ Add New**
<insert image here>
Click **Choose File**. Navigate to **MyFirstView.html** and click **Open**
<insert image here>
In the left pane, click on the folder you want your view to be saved to. We will save it to **DigitalWorkplace/Content/Templates/**
<insert image here>
Click **Save**
<insert image here>
### Selecting your View
In the left pane of the View Manager, navigate down the folder tree to **DigitalWorkplace/Content/Templates/**. Select **MyFirstView.html**. The html of our custom view will now appear in the **Edit** Panel and the direct link to it will appear in the **Template Path** panel.
<insert image here>
Your view is now editable within the View Manager and accessible to Akumina Widgets.

