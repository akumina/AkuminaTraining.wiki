## Applies to
Akumina Foundation 3.4 and later

## Overview
The Akumina Foundation Site uses SharePoint for search within the typeahead in the upper right of the site. The default steps in the framework assume certain fields and elements to be present on the site. It is possible to override these functions to allow for customization; this article details the steps needed to do so.

## Default functionality
The type ahead search function is enabled by the following step within the Akumina framework:
* ShippedSteps.InitializeSearchFields - this binds the type ahead to the search box on the site. It handles the mechanics of getting and rendering search results from the API.

The default step assumes the following elements:
* A button with the class "ia-search-site-btn" - This element when pressed will initiate the site search.
* A button with the class "ia-search-directory-btn" - This element when pressed will initiate the directory search.
* A text field with the class "ia-search-combo-box" that sits inside an element with the class "ak-search-sites-fields" - This text box is what the type ahead is bound to.
* A text field with the class "ia-search-combo-site-name" - This controls whether the type ahead searches all sites or just the current. When the value of this element is "current" then the search will look to the current site only.

## Overriding the default functionality: Overview

In order to override this functionality, it is necessary to do the following:
* Disable the default steps from running
* Use your own steps to replace the functionality

## Disable the default steps
_For more information, please see [Page Life Cycle framework: execution steps](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle-framework:-execution-steps)_

Turning off the type ahead required suppressing the INITSEARCHFIELDS step, which is done via the following property:

> Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_INITSEARCHFIELDS = false;

In the code below, we prevent the INITSEARCHFIELDS step from running, with the intention of replacing the type ahead with our own (in the next section).

    if ((typeof LoaderConfiguration.Custom) === 'undefined') {
	
      //Add shipped steps to loader
	
      LoaderConfiguration.Custom = {
        Init: function (config) {
	
          //turn off typeahead
          Akumina.Digispace.ConfigurationContext.CONSTANTS.LOADER_STEPS_ENABLE_INITSEARCHFIELDS = false;
	
          }
        }
    }