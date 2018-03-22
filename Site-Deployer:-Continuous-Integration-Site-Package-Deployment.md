![](https://akuminadownloads.blob.core.windows.net/wiki/SitePackages/SiteDeployer-ConsoleApp.png)

## Applies to:
Akumina 4.0.0.0 and later

> Before proceeding, please review the [Site Package Overview](https://github.com/akumina/AkuminaTraining/wiki/Site-Package-Overview).

## Overview
An Akumina site is deployed via a site package; it is fundamentally a "package" of instructions, files, pages and other artifacts that determines what gets deployed into a site and/or site collection. This site package can be deployed either via the user interface in AppManager or via a console application. The console app uses the site collection credentials and your Site package name and will deploy the assets just like the Site Creator does, but from an automated command line. 

## Integration into build process
The console application allows continuous and unattended Akumina deployments; when integrated into a development process, a team of developers can collaborate on changes that are deployed into an Akumina site.

TBD: make changes that are committed into source control. 

## Comparison with using the Deployment Manager/Site Creator app
An Akumina site package is generally deployed via the Deployment Manager/Site Creator app inside AppManager. There are a number of considerations to this - it requires a user to login to the app manager, navigated screens, click to take actions and have the browser open while deployment occurs. The console app  offers a better and faster way to deploy site packages, and one that can be integrated with existing build tools and processes.

## Usage
The site deployer accepts several command line parameters:

| Property|  Description|
| ------------- |---------------------|
| assetdirectory | The name of the package to be deployed; this corresponds to the folder name of the site package.    |
| spurl | The URL of the site that the package will be executed against. |
| spuser |  The user to execute the package.    | 
| sppassword | The password of the user to execute the package.    |

To run the tool, you will use the following command (from a command prompt or batch file):

    Akumina.SiteDeployer.exe assetdirectory packageFolderName spuser user@tenant.onmicrosoft.com sppassword userpassword spurl https://tenant.sharepoint.com/sites/sharepointsitecollection

## Example:
In this example, we have a basic site package that only deploys a single list:
![](https://akuminadownloads.blob.core.windows.net/wiki/SitePackages/SiteDeployer-packageFolderName.png)

After running the tool, the resulting output inside the site, a deployed list as well as content:
![](https://akuminadownloads.blob.core.windows.net/wiki/SitePackages/SiteDeployer-NewList.png)

## Use cases and examples:






