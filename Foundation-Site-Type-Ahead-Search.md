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
* Add a new GenericSearchList control instance for the typeahead
* Add the GenericSearchList instance to the master page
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

## Add a new GenericSearchList control instance for the typeahead
This control will provide the search results while allowing the easy changing of the display of the results.


## How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Paste the Widget Definition within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. In the Management Apps tab of AppManager, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (StockList.html). Click “Save”. Repeat for StockListChart.html.
5. In the Management Apps tab of AppManager, click on the Widget Manager app. Then click on Add Widget. Create your widget with the values in the Widget Manager – Widget Definition section. Click Save & Exit
6. In the Manage Widgets window, find StockTicker and click its ‘View Widget Definitions’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
7. Copy the Widget Snippet of your Widget Instance.
8. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
9. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
10. Refresh the page. You will see your Stock Ticker Widget

## Widget Definition
```javascript
if ((typeof Akumina.AddIn.StockTickerWidget) === 'undefined') {
	Akumina.AddIn.StockTickerWidget = function () {
		var _cur = this;
		
		this.GetPropertyValue = function (requestIn, key, defaultValue) {
            var propertyValue = "";

            for (var prop in requestIn) {
                if (key.toLowerCase() == prop.toLowerCase()) {
                    propertyValue = requestIn[prop];
                    break;
                }
            }

            return (propertyValue == undefined || propertyValue.toString().trim() == "") ? defaultValue : propertyValue;
        };
		
		this.SetDefaultsProperties = function (requestIn) {
            var requestOut = requestIn;

            requestOut.SenderId = _cur.GetPropertyValue(requestIn, "id", "");
            requestOut.DisplayTemplateUrl = _cur.GetPropertyValue(requestIn, "displaytemplateurl", "");
            requestOut.StockList = _cur.GetPropertyValue(requestIn, "stocklist", "");
            requestOut.callbackMethod = _cur.GetPropertyValue(requestIn, "callbackmethod", "");

            return requestOut;
        };
		
		this.Init = function (StockTickerRequest) {
            _cur.appWebUrl = decodeURIComponent(Akumina.AddIn.Utilities.getQueryStringParameter("SPAppWebUrl", ""));
            _cur.hostUrl = decodeURIComponent(Akumina.AddIn.Utilities.getQueryStringParameter("SPHostUrl", ""));
            _cur.StockTickerRequest = _cur.SetDefaultsProperties(StockTickerRequest);
            _cur.StockTickerRequest.EditMode = Akumina.AddIn.Utilities.getEditMode();
			var widgetName = "StockTicker";
            Akumina.Digispace.WidgetPropertyViews.AddViewForProperty(widgetName, "DisplayTemplateUrl", "TemplatePicker");
			
            _cur.Prerender();
        };
		
		this.Prerender = function () {
            var targetDiv = this.StockTickerRequest.SenderId;
            $("#" + targetDiv).html(Akumina.Digispace.ConfigurationContext.LoadingTemplateHtml);
            Akumina.Digispace.AppPart.Eventing.Subscribe('/loader/completed/', _cur.Render);
			Akumina.Digispace.AppPart.Eventing.Subscribe('/widget/updated/', _cur.RefreshWidget);
        };
		
		this.Render = function () {
            
            var stocklist = _cur.StockTickerRequest.StockList;
			
			$.getJSON('https://finance.google.com/finance/info?client=ig&q=' + stocklist + '&callback=?', function (response) {
						_cur.Success(response);
			});
		};
		
		this.RefreshWidget = function (newProps) {
		
			if (newProps["id"] == _cur.StockTickerRequest.SenderId) {
				_cur.StockTickerRequest = _cur.SetDefaultsProperties(newProps);
				_cur.Render();
			}
		
		};
		
		this.Success = function(response)
		{
			var data = {};
		    data.Items = [];
			data.SenderId = _cur.StockTickerRequest.SenderId;
			for (i = 0; i < response.length; i++) {
				var stockInfo = response[i];	
				var title = stockInfo.t;
				var url = "http://finance.yahoo.com/q?s=" + stockInfo.t;
				var chart = "http://chart.finance.yahoo.com/z?s=" + stockInfo.t + "&t=1d";
				var changeValue = parseFloat(stockInfo.c);
				var changeIsPositive = changeValue >= 0;
				var stockPrice = stockInfo.l;
				var differential = stockInfo.c;
				var percent = stockInfo.cp;
				var time = stockInfo.lt;
					
					
				var stockItem = {
					"Title": title,
					"StockTitle": title, 
					"Url": url,
					"Positive": changeIsPositive,
					"Price": stockPrice,
					"Differential": differential,
					"Percent": percent,
					"Time": time,
					"Chart": chart

				};                    
				data.Items.push(stockItem);
		    }				
			
		    if (!_cur.StockTickerRequest.EditMode) {
				_cur.BindTemplate(_cur.StockTickerRequest.DisplayTemplateUrl, data, _cur.StockTickerRequest.SenderId);
		    }		
		};
            
		this.BindTemplate = function (templateUri, data, targetDiv) {
			new Akumina.Digispace.AppPart.Data().Templates.ParseTemplate(templateUri, data).done(function (html) {
			    $("#" + targetDiv).html(html);
		    });
		};
	}
};
```
### if ((typeof Akumina.AddIn.StockTickerWidget) === ‘undefined’)
We define the Stock Ticker widget with this line.

### this.GetPropertyValue
Helper method to get properties

### this.SetDefaultProperties
We set the default values to properties if nothing is passed in for them.

### this.Init
this.Init calls the functions to render the widget. We also specify the widget name that we will use for the Widget Class step and we subscribe the widget to the Template Picker.

### this.Prerender
this.Prerender defines what will show while the widget is rendering. We use subscriptions to call the this.Render function when loading is complete and this.RefreshWidget when the widget is updated.

### this.Render
We make a GET call to google finance with our stocklist values as paramters. Upon successful query we call the Success function

### this.Success
We assign the results from our GET to values to be used in our template

### this.BindTemplate
We bind our data to our template and render

### this.RefreshWidget
this.RefreshWidget resets the properties and calls this.Render

## Template
Create a file called StockTicker.html and paste the following markup within
```html
<style>
    .ia-announcement-wrapper
    {
        background-color:white; 
		padding:10px;
    }
</style>
<div class="interAction">
    <div class="ia-announcement-wrapper">
        <div class="ia-control-header">
            <span class="ia-control-header-icon fa fa-{{WebPartIcon}}"></span>
            <h3 class="ia-control-header-heading">{{WebPartTitle}}</h3>
        </div>
        <div class="ia-announcements">
            <ul>
                {{#Items}}
                <li>
                    <h4 class="ia-announcement-title"><a href="{{Url}}">{{StockTitle}}</a></h4>
					{{#if Positive}}
                    <p class="ia-annoucement-summary">{{Price}} <font color="green"> {{Differential}} ({{Percent}}%)</font>
					<br/>
					{{Time}}</p>
					{{else}}
					<p class="ia-annoucement-summary">{{Price}} <font color="red"> {{Differential}} ({{Percent}}%)</font>
					<br/>
					{{Time}}</p>
					{{/if}}
                </li>
                {{/Items}}
            </ul>
        </div>
    </div>
</div>
```
Create a file called StockTickerChart.html and paste the following markup within
```html
<style>
    .ia-announcement-wrapper
    {
        background-color:white; 
		padding:10px;
    }
</style>
<div class="interAction">
    <div class="ia-announcement-wrapper">
        <div class="ia-control-header">
            <span class="ia-control-header-icon fa fa-{{WebPartIcon}}"></span>
            <h3 class="ia-control-header-heading">{{WebPartTitle}}</h3>
        </div>
        <div class="ia-announcements">
		{{#Items}}
            <img class="stockticker-chart" src="{{Chart}}">
		{{/Items}}
        </div>
    </div>
</div>
```
## Widget Manager - Widget Definition
![image 11](https://akumina.azureedge.net/wiki/training/images/custom_widget/image11.png)

### WidgetName
StockTicker

### WidgetClass
Akumina.AddIn.StockTickerWidget

### WidgetProperties

##### Property Name
Stocklist

##### Property Value
MSFT,APPL,ATVI,AMZN,GOOG

##### Property Type
Text

###WidgetViews
![image 12](https://akumina.azureedge.net/wiki/training/images/custom_widget/image12.png)

#### View 1

##### View Name
View 1

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/StockList.html

#### View 2

##### View Name
View 2

##### Relative Template Url
/Style Library/DigitalWorkplace/Content/Templates/StockListChart.html

## Widget Manager – Widget Instance
![image 13](https://akumina.azureedge.net/wiki/training/images/custom_widget/image13.png)

### Title
Stock Ticker 1

### WidgetProperties

#### Stocklist – Property Value
MSFT,AAPL,ATVI,AMZN,GOOG

### WidgetOptions

#### View 1

##### Display View
Checked

##### Selected View
Selected

#### View 2

##### Display View
Checked

##### Selected View
Selected

## Widget Manager - Widget Snippet
![image 14](https://akumina.azureedge.net/wiki/training/images/custom_widget/image14.png)

## Widget Manager – Change the View and Property Value
In your Digital Workplace Site, click on the Akumina Icon in the Rail, click on the pencil, then click on your StockTickerWidget to bring up the Widget Manager. Change the view to View 2. Add TSLA to the stocklist. Click Update. The new view will be showing daily charts for all of the stocks and the TSLA stock info will now appear
<insert image here>
<insert image here>


## Add the GenericSearchList instance to the master page
In the default master page, add in the following (where bb73a843-0970-4ce0-82f2-7d0c7e6cf41f is the instance id):

    <div class="ak-search-typeahead-container" style="display:none;">
      <div rel="Search Results" class="ak-widget" id="bb73a843-0970-4ce0-82f2-7d0c7e6cf41f"></div>
    </div>

In the default master page, this would be placed in the div with class "ak-search-sites-fields", after the line:

    <!-- end .interaction -->

## Use your own steps to replace the functionality
We must add in steps to replace the functionality of the type ahead. We must add in 2 steps:
* SetSearchVariablesInContext - this will set the properties for the search including which element to use, the search page and others. 
* BindSearchBox- this binds the search box to use the genericsearchlist control

To add our custom steps, we create objects in the AdditionalSteps namespace.


    if ((typeof AdditionalSteps.MoreSteps) === 'undefined') {
    
      AdditionalSteps.MoreSteps = {
    
        Init: function () {

          var steps = [];

          steps.push({
            stepName: "Parallels",
            additionalSteps: [
              {
                  name: "SetSearchVariablesInContext",
                  callback: DevTrainingSteps.SetSearchVariablesInContext.Init
              },
              {
                  name: "BindSearchBox",
                  callback: DevTrainingSteps.BindSearchBox.Init
              }
            ]
          });

          return steps;

        }        
      }
    }

Next, we add in our steps as shown below.

    // We first declare our object to house our steps.
    var DevTrainingSteps = DevTrainingSteps || {};
    
    if ((typeof DevTrainingSteps.BindSearchBox) === 'undefined') {
    	DevTrainingSteps.BindSearchBox = {
    		Init: function () {
    			var searchBox = $(Akumina.Digispace.ConfigurationContext.SearchBox);
    			var searchButton = $(Akumina.Digispace.ConfigurationContext.SearchButton);
    
    			// orig/dir
    			$('.ia-search-directory-btn').click(function (event) {
    				event.preventDefault();
    				ShippedSteps.InitializeSearchFields.NavigateToPeopleDirectory();
    			});
    			$('.ak-search-directory-icon ').click(function () {
    				$('.ak-search-sites-fields').removeClass('ak-active');
    				$('.ak-search-directory-fields').toggleClass('ak-active');
    				$('.ia-languagepicker-active').removeClass('active');
    				$('.ia-languagepicker-languages').hide();
    
    			});
    			$('.ak-search-sites-icon ').click(function () {
    				$('.ak-search-directory-fields').removeClass('ak-active');
    				$('.ak-search-sites-fields').toggleClass('ak-active');
    				$('.ia-languagepicker-active').removeClass('active');
    				$('.ia-languagepicker-languages').hide();
    
    			});
    			$(document).on('click', function (event) {
    				if (!$(event.target).closest('.ak-header').length) {
    					$('.ak-search-directory-fields').removeClass('ak-active');
    					$('.ak-search-sites-fields').removeClass('ak-active');
    				}
    			});
    			$('.interAction .ia-search-combo-site-list').click(function (e) {
    				e.preventDefault();
    				$(this).children('.ia-search-combo-site-list-dropdown').slideToggle();
    				$('.ia-search-combo-site-list-icon').toggleClass('fa-caret-down');
    				$('.ia-search-combo-site-list-icon').toggleClass('fa-caret-up');
    			});
    			$('.interAction .ia-search-combo-site-list-dropdown a').click(function () {
    				var title = $(this).html();
    				$('.ia-search-combo-site-name').html(title);
    			});
    			// orig/dir
    
    
    			$(searchButton).click(function (event) {
    				event.preventDefault();
    				DevTrainingSteps.BindSearchBox.SiteSearch();
    			});
    
    			$(searchBox).keypress(function (e) {
    				if (e.which == 13) {
    					e.preventDefault();
    					DevTrainingSteps.BindSearchBox.SiteSearch();
    				}
    			});
    
    			$(searchBox).on("input", function () {
    				var term = this.value;
    				DevTrainingSteps.BindSearchBox.SetHashValue(term);
    				var typeahead = Akumina.Digispace.ConfigurationContext.SearchTypeAheadContainer;
    				if (term.length > 2) {
    					$(typeahead).show();
    					RenderChildWidgetsInContainer(typeahead);
    				} else {
    					$(typeahead).hide();
    				}
    			});
    
    			Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
    		},
    		SetHashValue: function (searchTerm) {
    			if (searchTerm == '') {
    				window.location.hash = '';
    			} else {
    				window.location.hash = '#term=' + searchTerm;
    			}
    		},
    		SiteSearch: function () {
    			var searchBox = $(Akumina.Digispace.ConfigurationContext.SearchBox);
    			var searchText = $(searchBox).val();
    
    			var searchUrl = '';
    			var searchCurrentSite = true;
    			var scopeCondition = '';
    			var searchPage = window.location.pathname.toLowerCase().endsWith(Akumina.Digispace.ConfigurationContext.SearchPage.toLowerCase());
    
    			searchUrl = Akumina.Digispace.ConfigurationContext.SearchPage;
    
    			var searchObj = {
    				"k": searchText,
    				"l": 1033
    			};
    			var searchObjJSON = JSON.stringify(searchObj);
    			var searchUrlParam = '#Default=' + encodeURIComponent(searchObjJSON);
    			location.href = searchUrl + searchUrlParam;
    
    			if (searchPage) {
    				location.reload();
    			}
    		},
    	}
    };

    if ((typeof DevTrainingSteps.SetSearchVariablesInContext) === 'undefined') {
        DevTrainingSteps.SetSearchVariablesInContext= {
            Init: function () {   
                Akumina.Digispace.ConfigurationContext.SearchPage = __getTemplatePrefix() + "/pages/search.aspx"
                Akumina.Digispace.ConfigurationContext.SearchBox = ".ia-search-combo #siteSearch";
                Akumina.Digispace.ConfigurationContext.SearchButton = ".ia-search-combo .ia-search-site-btn";
                Akumina.Digispace.ConfigurationContext.SearchTypeAheadContainer = ".ak-search-typeahead-container";

                Akumina.Digispace.AppPart.Eventing.Publish('/loader/onexecuted/');
            }
        }
    };
