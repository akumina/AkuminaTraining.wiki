## Applies to
Akumina Foundation 3.4.0.0 and later

## Download
You can download the code referenced in this article [here](https://github.com/akumina/AkuminaTraining/blob/master/DepartmentCheck/DepartmentCheck.zip)

## Overview
The AppManager's People Directory Sync App allows us to pull users from various data sources and sync them to our site. However, by default the People Directory Sync pulls *all* users from the data source. We can filter the users retrieved by the People Directory Sync by creating a **Custom User Processor**

## Creating a User Processor
A Custom User Processor takes the form of a Class that implements the **IPeopleDirectoryUserProcessor** interface.
```c#
using Akumina.Interchange.Core.Entities.Connector;
using Akumina.Interchange.Core.Interfaces;
using Akumina.Interchange.Services;
using Akumina.Logging;
using System;
using System.Collections.Generic;
using System.Linq;

namespace DepartmentCheck
{
    public class DepartmentCheckUserProcessService : BaseService, IPeopleDirectoryUserProcessor
    {
        private Dictionary<string, string> _options;

        public void Initialize(Dictionary<string, string> processorOptions)
        {
            _options = processorOptions;
        }

        public PeopleDirectoryFetchResult Execute(PeopleDirectoryFetchResult fetchedUsers)
        {
            try
            {
                //remove users without given name and surname
                //remove users with disabled accounts
                fetchedUsers.Users =
                    fetchedUsers.Users.Where(user =>
                        !string.IsNullOrEmpty(user.GetValueForProperty("GivenName")) &&
                        !string.IsNullOrEmpty(user.GetValueForProperty("Surname")) &&
                        !string.IsNullOrEmpty(user.GetValueForProperty("Department")) &&
                        (user.GetValueForProperty("AccountEnabled") != "" ? bool.Parse(user.GetValueForProperty("AccountEnabled")) : true)
                    ).ToList();

                fetchedUsers.UserCount = fetchedUsers.Users.Count;
            }
            catch (Exception e)
            {
                fetchedUsers.IsError = true;
                fetchedUsers.Message = $"\nError processing Users. {e.Message} {e.InnerException?.Message ?? ""}";

                TraceEvents.Log.Error(fetchedUsers.Message);
            }

            return fetchedUsers;
        }
    }
}
```
### IPeopleDirectoryUserProcessor
Extending the IPeopleDirectoryUserProcessor interface is required for the Custom UserProcessor to filter users for the People Directory Sync. It requires the following methods
```c#
void Initialize(Dictionary<string, string> fetcherOptions);
PeopleDirectoryFetchResult Execute(PeopleDirectoryFetchResult fetchedUsers);
```

### Initialize()
Any additional options for User Processing are set here

### Execute(PeopleDirectoryFetchResult fetchedUsers)
Within the Execute method the UserProcessor receives the user list that was retrieved by the PeopleFetcher. Within this method we can process the list of users and filter out ones we do not want to sync to the People Directory. For example, the processing we do in the [above section](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor#creating-a-user-processor) prevents blank, disabled users from being synced to the People Directory by removing a user if it meets all of the qualifications below:
* Their Given Name is blank
* Their Surname is blank
* Their Department value is blank
* Their account is disabled

## Walkthrough
We will use the [class above](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor#creating-a-user-processor) to add a basic User Processor that prevents blank, disabled users from being synced to the People Directory by removing a user if it meets all of the qualifications below:
* Their Given Name is blank
* Their Surname is blank
* Their Department value is blank
* Their account is disabled

### Creating your User Processor dll
Create a new class library project called **DepartmentCheck** within Visual Studio. Within your new project, add a new C# class called **DepartmentCheckUserProcessService.cs** and paste the c# code snippet from [the section above](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Custom-User-Processor#creating-a-user-processor). Ensure your project has the references highlighted below.
![processor1](https://akumina.azureedge.net/wiki/training/images/people_fetcher/processor1.png)

Save and build your solution. Open your solution in File Explorer and Navigate to your Debug folder at **...\DepartmentCheck\bin\Debug**. You will see your **DepartmentCheck.dll** file.

Open your Hosted AppManager files, either in File Explorer if you are hosting locally or on a VM, or in an FTP manager if you are hosting on Azure. Within your Hosted AppManager files, navigate to the bin folder. Paste your DepartmentCheck.dll within.
![processor2](https://akumina.azureedge.net/wiki/training/images/people_fetcher/processor2.png)

### Editing the unity.interchange.config file
Locate your **unity.interchange.config** file within the root of your Hosted AppManager files. Edit it within a text editor. Insert the following after ```<assembly="Akumina.Infrastructure" />```.
```xml
<assembly name="DepartmentCheck" />
```
Insert the following after ```<namespace="Akumina.Interchange.Core.Factory" />```.
```xml
<namespace name="DepartmentCheck" />
```

Next, locate the following line
```xml
<registertype="IPeopleDirectoryUserProcessor"mapTo="PeopleDirectoryUserProcessorService" />
```
This entry within the the **unity.interchage.config** sets the default UserProcessor *class* for the People Directory Sync. We will need to change this line to have it to point to our *class* name, which in this case is **DepartmentCheckUserProcessService**. The modified line is shown below
```xml
<register type="IPeopleDirectoryUserProcessor" mapTo="DepartmentCheckUserProcessService" />
```

### Synchronizing Users with your new UserProcessor
Within AppManager, go to the People Directory Sync app inside the Management Aps tab. Select whatever data source you like and click **Synchronized**. Your new UserProcessor will filter the results.
![image 6](https://akumina.azureedge.net/wiki/training/images/people_fetcher/image6.png)
![processor4](https://akumina.azureedge.net/wiki/training/images/people_fetcher/processor4.png)


## Download
You can download the code referenced in this article [here](https://github.com/akumina/AkuminaTraining/blob/master/DepartmentCheck/DepartmentCheck.zip)

## Additional Articles
* [Adding Attributes to the People Directory View](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Adding-Attributes-to-the-People-Directory-View)
* [Overview](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Overview)
* [Custom Data Source](https://github.com/akumina/AkuminaTraining/wiki/People-Sync:-Creating-a-Custom-Data-Source)

