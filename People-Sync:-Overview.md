## Applies to
Akumina Foundation 3.3.0.0 and later

## What is the People Sync?

Most Intranets require up to date information on people associated with the enterprise. This presents the administrator with two problems.

1. How to retrieve and display people's information on an Intranet
2. How to ensure the information is *up to date*

The Akumina Framework provides turnkey solutions to both problems. The latest information on people within the enterprise is synced with the Akumina Foundation Intranet via the People Directory Sync Management app.
<insert image of PeopleSync app here>

And this information is displayed in a searchable and filterable manner on the front end of the Akumina Foundation Intranet site via the People Directory Widget.
<insert image of the People Directory Widget here>

## People Directory Sync App
The People Directory Sync Management App within the AppManager provides a UI for a business user to manually initiate a People Sync. A People Sync is a threefold process. First, users and their associated data are retrieved from the specified Data Source. Second, the list of retrieved users pass through a filter which removes any undesired users from the sync. And lastly, the users are written into the aadusers.xml file.

### aadusers.xml
The aadusers.xml file is where the User Data is stored and referenced by the People Directory Widget and the Directory Search Widget. Each User has an individual xml tag for them and within that tag, all associated data with the particular user is stored within attributes. Below is a sample user tag.
<user tag from aadusers.xml>

The location of aadusers.xml file has to be specified within the **interchange.settings.config** file under the **TempUploadPath** key. 
<sample tempuploadpath>
**The specified folder path must exist or the People Sync will not execute.**

### Data Sources
#### Azure Active Directory Rest
Fetches data from the enterprise's Azure Active Directory. The Enterprise Azure Active Directory is determined from the AAD keys set within the DigispaceConfigurationIDS_AK list. The Azure Active Directory Rest runs a differential People Sync which only updates changes from the previous People Sync.

#### SharePoint Profiles
Fetches data stored within the SharePoint Profiles of the site. It should be noted there are *fewer* attributes for users available within SharePoint Profiles compared to Azure Active Directory profiles.

#### Azure Active Directory (Intranet 365)
Fetches data from the enterprise's Azure Active Directory. This is specifically for Intranets using Akumina's Intranet365 iteration of the directory.

#### Custom
Developers can fetch data from a Custom Data Source by creating a class that extends the [IPeopleDirectoryUserFetcher interface](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Creating-a-Custom-Data-Source).

### Attribute Filtering
After Users are initially fetched, the list of Users are passed to a UserProcessorService, within which, users are removed based on the values of their attributes. Developers can implement a Custom User Processor Service be creating a class that extends the [IPeopleDirectoryUserProcessor interface](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor).

## People Directory Widget

### Search

### Filters

## Additional Articles:

