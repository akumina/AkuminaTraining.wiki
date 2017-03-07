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
We’ll cover this file by sections

####public override string AssetDirectory	
We set the AssetDirectory property here, which is used when some steps access the AssetDirectory inside of the SiteDefinitions folder. In this case, our Asset Directory is named SampleSite. Asset Directories will be discussed in depth under the SiteDefinitions section of the document.

####public override string Javascript
The Javascript property is used to load the provisioning javascript file into your deployment view. The folder path to the provisioning javascript should be set here. We will go into detail about the provisioning javascript file within the SiteDefinitions section.

####public override string FriendlyName
This is the name of the site definition that will show up within the drop down menu of the Digital Workplace Deployment App view.

####public override string ClassName
This is the class name that the deployment view will refer to your site under. This class name must begin with **SiteCreator** followed by **.<UniqueClassName>**. The class name here must correspond with the class within your provisioning javascript.

####public override List<ISiteProvisionerStep> Steps
Here is where we add our steps to the step list (so they show up in Digital Workplace Deployment App). Our step list must be of the type List<ISiteProvisionerStep>() and our entries are just instances of our classes that inherit the ISiteProvisionerStep interface. In this case we’re adding the EnsureAssetDirectoryExists step, the CheckPreReqs step, and the Sample step. We will discuss step classes under the C# classes that inherit the ISiteProvisioner Step interface section.

####public override List<SiteProvisionerSettingsField> UserSettings
Here is where we add user inputs to the Digital Workplace App. Our input list must be of the type List<SiteProvisionerSettingsField>() and our entries are instances of the SiteProvisionerSettingsField class. In this case, we have any user inputs so we return an empty List<SiteProvisionerSettingsField>() object. We will discuss adding user input fields in the Sample Step Code – With User Inputs section.

###SiteProvisionerSiteBase
As we know, our C# class must inherit the SiteProvisionerSiteBase class. Simply put, the SiteProvisionerSiteBase class is an abstract class that fulfills the ISiteProvisionerSite interface and performs some backend work to allow our custom site definition and its steps show up in the Digital Workplace Deployment App.
```c#
public abstract class SiteProvisionerSiteBase : ISiteProvisionerSite
```
###ISiteProvisionerSite
The SiteProvisionerSiteBase class implements the ISiteProvisionerSite interface, which is shown below
```c#
public interface ISiteProvisionerSite
{
	SiteProvisionerProperties Properties { get; set; }
	ApplicationContext Context { get; set; }
	string AssetDirectory { get; }
	string FriendlyName { get; }
	string Javascript { get; } 
	List<ISiteProvisionerStep> Steps { get; }
	List<SiteProvisionerSettingsField> UserSettings { get; }
	SiteProvisionerResponse ExecuteSteps();
	SiteProvisionerResponse ExecuteStepByName(string stepName);        
}
```
