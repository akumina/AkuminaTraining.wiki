# Overview
The Deployment Manager (or Site Creator) App is allows the creation of sites and/or deployment of artifacts within those sites. Here is a foundation site, an example of a site deployed using a site package:
![](http://akumina.com/learning-center/ImagesExt/image479_0.png)

These are called "Site Packages", and are available for selection via the deployment manager:

![A list of site packages shown in the deployment manager.](http://akumina.com/learning-center/ImagesExt/image656_6.png)

Each site package has properties defined, which allow the end user to enter the value in the process of creating or deploying a site. These properties can be simple types such as a textbox, checkbox, dropdown, etc, or more complex such as an image upload, as shown below:
![](http://akumina.com/learning-center/ImagesExt/image656_14.jpg)

The site package is a collection of steps that get executed by the Deployment Manager; those steps in turn execute instructions. It is a programmable framework using the SDK and for more information look at the SDK documentation [here](https://github.com/akumina/AkuminaTraining/wiki/Deployment-Manager:-Custom-Site-Definition-Components).

# Site Package folders
The Site Package instructions are located in **_AppManager path_/SiteDefinitions/** - and inside each folder are the instructions needed for the common steps in the site packages.

![The folders for the DigitalWorkplace site package](https://akuminadownloads.blob.core.windows.net/wiki/SitePackages/SitePackages-folders.png)

| Folder|  Description|
| ------------- |---------------------|
| catalogs| Whether multiple languages are visible on the site (ie more than one is site visible).  | 
| DefaultLanguage| The default language of the current site. |
| IsMultiLingualEnabled|  Whether multilingual is enabled on the site.    | 
| SiteVisibleLanguages| An array of the languages that are marked as site visible.    |
