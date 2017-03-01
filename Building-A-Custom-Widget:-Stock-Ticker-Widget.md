#Custom Widget - Stock Ticker
##Screenshot
<insert image here>

##How to Deploy
1. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
2. Paste the Widget Definition within digitalworkplace.custom.js
3. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. In the Management Apps tab of Interchange, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (StockList.html). Click “Save”. Repeat for StockListChart.html.
5. In the Management Apps tab of Interchange, click on the Widget Manager app. Then click on Add Widget. Create your widget with the values in the Widget Manager – Widget Definition section. Click Save & Exit
6. In the Manage Widgets window, find StockTicker and click its ‘View Widget Definitions’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
7. Copy the Widget Snippet of your Widget Instance.
8. Paste the snippet into a Content Editor Web Part on a page within the site. Publish the page.
9. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
10. Refresh the page. You will see your Stock Ticker Widget

##Widget Definition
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

