## Applies to
Akumina Foundation 3.4.0.0 and later

## Overview
* Turning Off Interchange Query Key Validation Step
* Turning Off Init Tray

## Overview
The Interchange Query Key Validation Step check ensures that there is a valid Interchange Query Key within the DigispaceConfigurationIDS_AK. However, this value is only set on initial deployment of an Akumina Foundation Site or whenever the configuration settings are updated, making the repeated checking of an already verified value unnecessary. Therefore, a quick way to improve page load performance is to deactivate this step. We do so below.
## Walkthrough
Within your digitalworkplace.custom.js file insert the following block to turn off the Interchange Query Key Validation Step.
```js
var LoaderConfiguration = LoaderConfiguration || {
}

if ((typeof LoaderConfiguration.Custom) === 'undefined') {
	//Deactivate steps within the LoaderConfiguration.Custom Object
    LoaderConfiguration.Custom = {
        Init: function (config) {
            Akumina.AddIn.Logger.WriteInfoLog('LoaderConfiguration.Custom.Init');
            Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_VALIDATEINTERCHANGEKEY = false;
		}
	}
}
```