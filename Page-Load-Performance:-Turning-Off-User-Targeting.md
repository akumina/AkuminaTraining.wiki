## Applies to
Akumina Foundation 3.4.0.0 and later

## Overview
User Targeting is a large component of the out-of-the-box Akumina Foundation Site and takes up a large segment of the Page Life Cycle. Therefore, sites that are *not* utilizing User Targeting should deactivate the following out-of-the-box Page Life Cycle steps to improve Page Load Performance.
* Fetching User Properties
* Load Dashboard Widgets
* Initializing Rail

## Walkthrough
Within your digitalworkplace.custom.js file insert the following block to turn off the steps used by the User Targeting Feature.
```js
var LoaderConfiguration = LoaderConfiguration || {
}

if ((typeof LoaderConfiguration.Custom) === 'undefined') {
	//Deactivate steps within the LoaderConfiguration.Custom Object
    LoaderConfiguration.Custom = {
        Init: function (config) {
            Akumina.AddIn.Logger.WriteInfoLog('LoaderConfiguration.Custom.Init');
			//Deactivate Fetching User Properties Step
            Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_FETCHUSERPROPERTIES = false;
			//Deactivate Load Dashboard Widgets Step
			Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_LOADDASHBOARDWIDGETS = false;
			//Deactivate Initializing Rail Step
			Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_INITRAIL = false;
		}
	}
}
```



