## Applies to 
Digital Workplace 3.3.0.0

## Main Components of the SDK
### The SDK Harness
This provides a mini-MVC application that provides the authentication and debugging environment to build your application. It contains the default functionality required by InterChange.
You can access the login page by navigating to /Login
<insert image here>

### Areas (MVC Concept)
When using the Content App SDK, your Content App essentially is an ‘Area’ inside of an MVC application. Both the Harness and InterChange interact with your Content App through this technology. [To read more about Areas, visit the following MSDN link](https://msdn.microsoft.com/en-us/library/ee671793(v=vs.100).aspx).

### IContentApp Interface
This interface is the main interface used by InterChange in order to register your Content App for use. It also exposes functionality from the Harness to abstract crucial functionality from the core framework.
```c#
namespace Akumina.Interchange.Core.Interfaces
{
	public interface IContentApp
	{
		List<CustomSettingsField> UserSettings { get; set; }
		List<CustomNavigationItem> Navigation { get; }
		IContentAppService Service { get; set; }
		string Title { get; set; }
		string ListName { get; set; }
		string AdminGroup { get; set; }
		string SharepointURL { get; set; }
		string ListId { get; set; }
		string Layout { get; set; }
	}
}
```
### Sample Use
```c#
namespace YourContentApp
{
	[Export(typeof(IContentApp))]
	public class YourAppTypeName : IContentApp
	{
		public string AdminGroup
		{
			get;set;
		}
		public string Layout
		{
			get;set;
		}
		public string ListId
		{
			get;set;
		}
		public string ListName
		{
			get;set;
		}
		public List<CustomNavigationItem> Navigation
		{
			get;
		}
		public IContentAppService Service
		{
			get;set;
		}
		public string SharepointURL
		{
			get;set;
		}
		public string Title
		{
			get;set;
		}
		public List<CustomSettingsField> UserSettings
		{
			get;set;
		}
	}
}
```
### UserSettings
**UserSettings** are collected from the InterChange admin when choosing a list to use with your Content App. These settings will be made available to you under this property. You can hard code temporary settings for use in your application. They will be filled with actual settings from the user once added to InterChange.
Example of using Settings in your Custom Content App and how it shows up in InterChange
```c#
UserSettings = new List<CustomSettingsField>();
UserSettings.Add(new CustomSettingsField() { Name = "SDK FIELD 1", HelpText = "SDK HELP TEXT 1", Value = "SDK HARNESS 1" });
UserSettings.Add(new CustomSettingsField() { Name = "SDK FIELD 2", HelpText = "SDK HELP TEXT 2", Value = "SDK HARNESS 2" });
UserSettings.Add(new CustomSettingsField() { Name = "SDK FIELD 3", HelpText = "SDK HELP TEXT 3", Value = "SDK HARNESS 3" });
```
<insert image here>
### Navigation
Navigation is a Generic List of Links that will show in the Left hand navigation pane. This exposes a way for you to provide navigation around your application. InterChange and the Harness will automatically bind this data.
### Service (IContentAppService)
Service is your mini Data Layer for talking to SharePoint. This should help speed up your development and provide basic CRUD operations when working with Lists and Items. You can certainly call the SharePoint API’s directly, but this layer should be much easier to use.
```c#
namespace Akumina.Interchange.Core.Interfaces
{
	public interface IContentAppService
	{
	List<ActionResultMessage> Publish(Item item);
	List<ActionResultMessage> Update(Item item);
	List<ActionResultMessage> Add(Item item);
	Item Get(string itemId);
	CamlQueryResponse<List<Item>> GetList(Paging paging);
	MappingUser GetCurrentUser();
	}
}
```
