## Applies to
Digital Workplace 3.3.0.0 and above

## Overview
The [Site Creator SDK](https://github.com/akumina/AkuminaTraining/wiki/Site-Creator:-Custom-Site-Definition-Components) allows us to define custom site definitions to **subsites** as well as root sites. A subsite definition is essentially the same as a root site definition with the following differences:
* Subsite Definitions require User Input for the **Title**, **Url**, and whether or not to **Inherit Permissions**
* Subsite Definitions require a step that creates a new Subsite from user inputs
* Subsite Definitions do not need to provision branding files
* Subsite Definitions do not need to provision page layout files
* Subsite Definitions do not need to provision Master Page files

The following article will go through the elements of a basic subsite definition

## The C# class inheriting the SiteProvisionerSiteBase class
This file inherits the SiteProvisionerSiteBase class and assembles our step classes into a list of steps which is seen in the Site Creator App UI. We will cover the differences between a [root site definition](https://github.com/akumina/AkuminaTraining/wiki/Site-Creator:-Custom-Site-Definition-Components#the-c-class-inheriting-the-siteprovisionersitebase-class) and the subsite definition here. A sample subsite instance, SampleSubSite.cs, is shown below.  
```c#
public class SampleSubSite : SiteProvisionerSiteBase
    {
        public override string AssetDirectory => "SampleSubSite";

        public override string Javascript => "~/SiteDefinitions/SampleSubSite/ProvisionerFiles/js/samplesubsite.js";

        public override string FriendlyName => "Sample Sub-site";

        public override string ClassName => "SiteCreator.SampleSubSite";

        public override bool IsVisible => true;

        public override List<ISiteProvisionerStep> Steps
        {
            get
            {
                var _steps = new List<ISiteProvisionerStep>
                {
                    new ValidateUserSettings(),
                    new CreateSiteFromUserSettings(),
                    new SetSecurityOnSite(),
                    new ProvisionLists(),
                    new UploadFiles(),
                    new AddPages(),
                    new AddControlsToPages(),
                    new SetHomePage(),
                    new ResetMasterPageInheritance()
                };
                return _steps;
            }
        }

        public override List<SiteProvisionerSettingsField> UserSettings
        {
            get
            {
                var userSettings = new List<SiteProvisionerSettingsField>
                {
                    new SiteProvisionerSettingsField
                    {
                        Name = "SubSite",
                        Description = "SubSite",
                        DefaultValue = new List<SiteProvisionerSettingsListItem> {},
                        Type = typeof(List<>)
                    },
                    new SiteProvisionerSettingsField
                    {
                        Name = "Title",
                        Description = "The Title of the site to be created",
                        DefaultValue = "",
                        Required = true
                    },
                    new SiteProvisionerSettingsField
                    {
                        Name = "URL",
                        Description = "The URL of the site to be created",
                        DefaultValue = "",
                        Required = true
                    },
                    new SiteProvisionerSettingsField
                    {
                        Name = "InheritPermissions",
                        Description = "Inherit permissions from the parent site",
                        DefaultValue = true,
                        Type = typeof(bool)
                    }                   
                };

                return userSettings;
            }
        }

    }
```
### Key Differences from the Root Site Definition
#### IsVisible => true
We always want our subsite definition to be visible.

#### UserSettings
We include user inputs for our Subsite Deployment.
##### SubSite
This allows the user to choose a previously deployed Subsite so individual steps can be rerun on it.
##### Title
The Title of the Subsite, this is a required text field for subsite deployment.
##### URL
The URL of the Subsite, this is a required text field for subsite deployment.
##### InheritPermissions
The Permissions of the subsite, this is a required boolean field for subsite deployment. When checked the subsite owners group will be the parent owners group. When unchecked the subsite owners group will be unique.
### Steps specific to Subsite Definitions
The following steps are required for Subsite Definitions
#### CreateSiteFromUserSettings
Retrieves the **Title** and **URL** user inputs and creates a site. This step is included with our ***SiteProvisioning.SampleSite*** project and can be modified for additional inputs.
#### SetSecurityOnSite
Retrieves the **InheritPermissions** user input and sets the owners group on the newly created site. This is within the ***Akumina.SiteProvision.CoreSteps dll***
