# Overview

# Use cases

# Code

Turning on and off steps:

	if ((typeof LoaderConfiguration.Custom) === 'undefined') {
		//Add shipped steps to loader
		LoaderConfiguration.Custom = {
			Init: function (config) {
	//had to use loader completed - this is due to the div existing in another addtionalmarkup html usually use 'eventsubscription'
				Akumina.AddIn.Logger.WriteInfoLog('LoaderConfiguration.Custom.Init');
	//turned off additional hit to validate query string end point
				Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_VALIDATEINTERCHANGEKEY = false;
	//turning off load user language settings based on user selector
		Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADUSERLANGSETTINGS = false;
			}
		}
	}

	The New way to add custom steps, notice the RETURN of the array now ,instead of the call directly to AddStepsAfter() like in 3.3

	//You can call "MoreSteps" anything you would like, as long as it is apart of the "AdditionalSteps" object
	//You can also create multiples, ie  AdditionalSteps.MyAdvancedSteps, AdditionalSteps.SomethingElse, it will always run  AdditionalSteps.XXYY.Init()
	if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
		AdditionalSteps.MoreSteps = {
			Init: function () {
				var steps = [];
				console.log('AdditionalSteps.MoreSteps.Init');
				steps.push({ stepName: "Parallels", additionalSteps: [{ name: "Get Language Setting From Profile", callback: iRobotSteps.LoadUserLanguageFromSPProfile.Init }] });
				return steps;
			}        
		}
	}
