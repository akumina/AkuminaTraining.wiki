## Applies to
Akumina Foundation 3.4.0.0 and later

## Overview

## Walkthrough
Within your digitalworkplace.custom.js file insert the following block to turn off the Interchange Query Key Validation Step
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