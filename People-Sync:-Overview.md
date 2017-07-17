## Applies to
Akumina Foundation 3.3.0.0 and later

## What is the People Sync?

Most Intranets require up to date information on people associated with the enterprise. This presents the administrator with two problems.

1. How to retrieve and display people's information on an Intranet
2. How to ensure the information is *up to date*

The Akumina Framework provides turnkey solutions to both problems. The latest information on people within the enterprise is synced with the Akumina Foundatio Intranet via the PeopleDirectorySync Management app.
<insert image of PeopleSync app here>

And this information is displayed in a searchable and filterable manner on the front end of the Akumina Foundation Intranet site via the People Directory Widget.
<insert image of the People Directory Widget here>

## PeopleDirectorySync App
The PeopleDirectorySync Management App within the AppManager provides a UI for a business user to manually initiate a People Sync. A People Sync is a threefold process. First, users and their associated data are retrieved from the specified Data Source. Second, the list of retrieved users pass through a filter which removes any undesired users from the sync. And lastly, the users are written into the aadusers.xml file.

### aadusers.xml
The aadusers.xml file is where the User Data is stored and referenced by the People Directory Widget and the Directory Search Widget. Each User has an individual xml tag for them and within that tag, all associated data with the particular user is stored within attributes. Below is a sample user tag.
<user tag from aadusers.xml>

The location of aadusers.xml file has to be specified within the **interchange.settings.config** file under the **TempUploadPath** key. 
<sample tempuploadpath>
**The specified folder path must exist or the People Sync will not execute.**

### Data Sources

### Attribute Filtering

## People Directory Widget

### Search

### Filters

## Additional Articles:

