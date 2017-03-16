# Applies to 
Digital Workplace 3.4 and above

# Overview
The Page Life Cycle is a series of steps that are executed when a user navigates to a page. This lifecycle contains default steps that execute certain actions, such as:
* Load user settings and properties
* Obtain a graph token
* Populating html markup
* Provide “Loading…” feedback to the user

This execution process can be modified by a developer by preventing steps from running and/or adding new steps to the life cycle.

> The UserContext can be manipulated via the page life cycle and widgets should be written to talk to UserContext

# Use cases
There are several use case where a developer would want to use this function, for example:
* Obtain the user's location - Contact an IP lookup service and put that information into the user context.
* Set the user's language based on their browser setting - Instead of the system default language, set the default language to the user's browser language.

Our example follows the second use case, as we will be using the browser language setting in place of the user selected one.

# Removing a step
Turning off an existing steps requires a developer to create a **LoaderConfiguration.Custom** object. In this object's **Init** method, we can turn off loader steps via the properties in **Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS**, but setting them to **false**:

> Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS = false;

In the example below, we prevent the VALIDATEINTERCHANGEKEY and LOADUSERLANGSETTINGS steps from running, with the intention of replacing the language setting with our own custom step (in the next example).

    if ((typeof LoaderConfiguration.Custom) === 'undefined') {
	
      //Add shipped steps to loader
	
      LoaderConfiguration.Custom = {
        Init: function (config) {
	
          //turned off additional 
          //hit to validate query
          //string end point
          Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_VALIDATEINTERCHANGEKEY = false;
	
          //turning off load user
          //language settings based
          //on user selector
          Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS = false;
	
          }
        }
    }

# Add custom steps
To add a custom steps, we create an object in the AdditionalSteps namespace.

> You can call "MoreSteps" anything you would like, as long as it is apart of the "AdditionalSteps" object

> You can also create multiples, ie  AdditionalSteps.MyAdvancedSteps, AdditionalSteps.SomethingElse, it will always run  AdditionalSteps.XXYY.Init()


In our example we declare a single step that will run the **Init** function of the object **LoadUserLanguageFromBrowser**.


    if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
    
      AdditionalSteps.MoreSteps = {
    
        Init: function () {

          var steps = [];

          steps.push({
            stepName: "Parallels",
            additionalSteps: [
              {
                name: "Get Language Setting From Profile",
                callback: LoadUserLanguageFromSPProfile.Init
              }
            ]
          });

          return steps;

        }        
      }
    }



