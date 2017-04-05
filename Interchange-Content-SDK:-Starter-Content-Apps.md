## Applies to
Digital Workplace 3.3.0.0 and later

# Starter Content Apps
## Simple Content App
The Simple Content App is a very basic 1-Controller, 1-View ‘Hello World’ style app that shows you the basics for creating your first Content App.
<insert image here>
<insert image here>

## Standard Content App
The Standard Content App is most likely the default use for many of your Content Apps. It provides Listing, Editing, Adding and Updating List Items. It allows you to completely change the UI around editing a List / List Item.
<insert image here>
<insert image here>

# Adding You Content App to Interchange
## Content App Packaging
Namespace of class inheriting from IContentApp should match your Controllers
## Uploading Your Content App Package
1. Log into Interchange
2. Click on Admin Tab
3. Choose **Content App Type Registration**
4. Click on **Upload new Content App package**
5. Browse to your zip file created in the **Content App Packaging** step above and click Upload
6. Please be aware uploading a content app package will recycle the app pool
7. Verify the progress output below the Upload button to validate your Content App was recognized and that the **Area** files get extracted properly
8. If you have server access, verify your Area folder shows up under webroot\Areas
9. Verify that your DLL has been extracted into webroot\target directory

