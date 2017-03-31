## Applies to
Digital Workplace 3.4.0.0 and above

## Overview
Akumina Digital Workplace allows easy integration of Users from a variety of data sources into a Digital Workplace Site. Out of the Box, Akumina Interchange has the powerful People Directory Sync app, which can synchronize users from SharePoint and Azure Active Directory to a site. 
<insert image here>

## Defining Users in XML
Users can also be defined within xml and synchronized to a Digital Workplace Site. Below is a sample user xml definition.
```xml
<Users xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<User ID="23497" DisplayName="Doe, John S" GivenName="John" MiddleInitial="S" Surname="Doe" Mail="jdoe@akuminasample.com" JobTitle="Developer" Organization="Sample Organization 1" Section="Sample Organization Product" Division="North America" Department="Engineering" OfficeLocation="Nashua, NH"/>
</Users>
``` 

## Retrieving Users from a Custom Data Source
We can easily create a custom data source by creating a class that extends the IPeopleDirectoryUserFetcher interface.
```c#
using Akumina.Common.Utilities;
using Akumina.Interchange.Core;
using Akumina.Interchange.Core.Entities.Connector;
using Akumina.Interchange.Core.Interfaces;
using Newtonsoft.Json;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Xml;
using System.Web;
using System.Web.Hosting;

namespace CustomPeopleFetcher
{
    public class CustomPeopleFetcher : IPeopleDirectoryUserFetcher
    {
        IConnectorService ConnectorServiceInstance;
        IPeopleDirectoryUserStorageHandler Storage;
        private Dictionary<string, string> _options;

        public CustomPeopleFetcher(IConnectorService _connectorService, IPeopleDirectoryUserStorageHandler _storageHandler)
        {
            ConnectorServiceInstance = _connectorService;
            Storage = _storageHandler;
        }

        public PeopleDirectoryFetchResult FetchUsers()
        {
            PeopleDirectoryFetchResult result = new PeopleDirectoryFetchResult() { IsComplete = false, IsError = true, Message = "Unknown Error" };

            #region Get all Users
            System.IO.StreamReader reader = null;

            try
            {
                //TraceEvents.Log.Error("\nRetrieving Users");
                Storage.Delete();

                var requestUrl = Path.Combine(HostingEnvironment.ApplicationPhysicalPath, "SiteDefinitions", "export.xml");

                System.Net.WebRequest request = System.Net.WebRequest.Create(requestUrl);

                var responseStream = request.GetResponse().GetResponseStream();

                reader = new System.IO.StreamReader(responseStream);

                string usersXml = reader.ReadToEnd();

                System.Xml.XmlDocument xmlDoc = new System.Xml.XmlDocument();
                xmlDoc.LoadXml(usersXml);

                List<PeopleDirectoryUser> aadUserList = Read(xmlDoc);

                result.Users = aadUserList;
                result.UserCount = aadUserList.Count;
                result.IsComplete = true;
                result.IsError = false;
                result.Message = string.Empty;
            }
            catch (Exception e)
            {

                result.IsError = true;
                result.Message = string.Format("\nError getting Users. {0} {1}", e.Message,
                    e.InnerException != null ? e.InnerException.Message : "");

                //TraceEvents.Log.Error(result.Message);
            }
            finally
            {
                if (reader != null)
                {
                    reader.Dispose();
                    reader = null;
                }
            }

            #endregion
            return result;
        }

        public void Initialize(Dictionary<string, string> fetcherOptions)
        {
            _options = fetcherOptions;
        }

        private List<PeopleDirectoryUser> Read(System.Xml.XmlDocument xmlDoc)
        {
            List<PeopleDirectoryUser> aadusers = new List<PeopleDirectoryUser>();

            try
            {
                List<KeyValuePair<string, string>> properties = null;

                foreach (System.Xml.XmlElement userNode in xmlDoc.SelectNodes("//User"))
                {
                    properties = new List<KeyValuePair<string, string>>();

                    foreach (System.Xml.XmlAttribute userPropAttribute in userNode.Attributes)
                    {
                        properties.Add(new KeyValuePair<string, string>(userPropAttribute.Name, userPropAttribute.Value));
                    }

                    aadusers.Add(new PeopleDirectoryUser(properties.ToArray()));
                }
            }
            catch (Exception ex)
            {
                aadusers.Clear();
                //TraceEvents.Log.Error(string.Format("Error detail: {0}", ex.InnerException.Message));
            }

            return aadusers;
        }
    }
}
```

### IPeopleDirectoryUserFetcher
Extending the IPeopleDirectoryUserFetcher interface is required for the custom data source to interact with the People Directory Sync. It requires the following methods
```c#
        void Initialize(Dictionary<string, string> fetcherOptions);
        PeopleDirectoryFetchResult FetchUsers();
```

### FetchUsers()
Here we fetch users from our custom data source and add them to a **List<PeopleDirectoryUser>** list object.

### Initialize(Dictionary<string, string> fetcherOptions)
Any additional options for the User Synchronization are set here.

### Read(System.Xml.XmlDocument xmlDoc)
As this current example is retrieving user data from an xml file, we've created the **Read** helper method to parse the xml information and return it within a **List<PeopleDirectoryUser>** list object.

## Walkthrough
TBD
