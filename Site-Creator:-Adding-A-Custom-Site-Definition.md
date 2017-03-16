# Adding a Custom Site Definition
The InterChange Site Creator Framework permits the integration and deployment of custom site definitions. In the following articles we will add a basic custom site definition from within the InterChangeSDK documents, called SiteProvisioning.SampleSite, to our Site Creator app within Interchange.

## Prerequisites
* A publishing site collection in Office 365
* Akumina InterChange (hosted on Azure) installed on Office 365
* InterChange Admin apps set accessible to a user group within the site
* The InterChangeSDK project

## Adding SiteProvisioning.SampleSite To InterChange
Within the InterChangeSDK project will be a project called SiteProvisioning.SampleSite. This is a basic example of a custom site definition we can deploy with the Digital Workplace Deployment App. 

Adding the SiteProvisioning.SampleSite project with the Digital Workplace Deployment App can be done in a few simple steps.

1. Build the SiteProvisioning.SampleSite project
2. Copy the SiteProvisioning.SampleSite.dll from $\InterChangeSDK\Main\Src\SiteProvisioning.SampleSite\bin\Debug over to Akumina.Interchange.Web\bin within your instance of InterChange (use FTP if you’re hosting it on Azure).
3. Copy the $\InterChangeSDK\Main\Src\SiteProvisioning.SampleSite\SiteDefinitions folder over to Akumina.Interchange.Web within your instance of InterChange 
4. Log into InterChange, go to the Digital Workplace Deployment App within the Management Apps tab. You should now see “SampleSite” appear in the dropdown.
Any custom site definitions can be added to the Digital Workplace Deployment App in the same manner.
