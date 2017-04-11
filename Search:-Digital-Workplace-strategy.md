## Applies to
Digital Workplace 3.3 and later

## Overview
The Digital Workplace uses SharePoint for site search. There are 2 places where site search is used:
* The Typeahead in the upper right of the site
* The Search results page located at [site collection url]/Pages/Search.aspx

## Typeahead Scopes
Our search uses 2 scopes, denoting the breadth of what structures the search should look in. These attach specific conditions to the typeahead.

| Scope         | Description           | Condition|
| ------------- |-------------| -----:|
| Current Site      | Information in the current web is searched. | ((ContentType=Item PageDataSiteId:_[web id]_)<br/>OR<br/>(ContentType<>Item WebId:_[web id]_))|
| Entire System      | Information in the entire site collection is searched.|   SPSiteURL:{SiteCollectionURL} |


