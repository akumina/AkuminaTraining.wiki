#Custom Site Definition Components
A Custom Site Definition will be contained within a C# project
<insert image here>
There are three elements within the project that are needed for your custom site definition to work with the Digital Workplace Deployment app
* A C# class that inherits SiteProvisionerSiteBase
* C# classes that inherit the ISiteProvisionerStep interface (our steps)
* A SiteDefinitions folder

We will go into each section in depth.

##The C# class inheriting the SiteProvisionerSiteBase class

This file inherits the SiteProvisionerSiteBase class and assembles our step classes into a list of steps which is seen in the Digital Workplace Deployment App UI. This class is required for the site to show up in the Digital Workplace Deployment App dropdown. You may have multiple classes that inherit the SiteProvisionerSiteBase class within a csproj, they will all show up in the Digital Workplace Deployment App dropdown. A sample SiteDefinition.cs, called SampleSite.cs, is shown below
```c#
public class SampleSite : SiteProvisionerSiteBase
    {
        public override string AssetDirectory
        {
            get
			{
                return "SampleSite";
            }
        }

		public override string Javascript
		{
			get
			{
				return “~/SiteDefinitions/SampleSite/ProvisionerFiles/js/samplesite.js”;
			}
		}

		public override string FriendlyName
		{
			get
			{
				return “Sample Site”;
			}
		}

		public override string ClassName
		{
			get
			{
				return “SiteCreator.SampleSite”;
			}
		}

		public override List<ISiteProvisionerStep> Steps
		{
			get 
			{
				var _steps = new List<ISiteProvisionerStep>();

				// Ensure AssetDirectory Exists
				_steps.Add(new EnsureAssetDirectoryExists()); 
				// Ensure site is a Publishing Site               
				_steps.Add(new CheckPreReqs());

				//Do something with Sample Step
				_steps.Add(new SampleStep());

				return _steps;
			}
		 }
		public override List<SiteProvisionerSettingsField> UserSettings 
		{
			get
			{
				return new List<SiteProvisionerSettingsField>();            
			}
		}
}
```
