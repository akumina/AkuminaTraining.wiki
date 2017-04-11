## Applies to
Digital Workplace 3.3 and later

## Overview
The Digital Workplace uses SharePoint for site search. There are 2 places where site search is used:
* The Typeahead in the upper right of the site
* The Search results page located at [site collection url]/Pages/Search.aspx

As the SharePoint search indexer does not index rendered content rendered via Javascript on the page, we use an indexer that will add the rendered page content to a list, which we then search.

## Indexer Execution
The indexer step is located at **CoreSteps.IndexPageData** and runs as one of the last steps in the page life cycle. This ensures the component runs after all widgets have been rendered on the page, allowing it to get the page content. This then calls into **Akumina.AddIn.JsPageData** to write the page content into the list _PageData_AK_ at the site collection root, along with the site id and the language, if multi language is turned on.

## Indexer List: PageData_AK



## Scopes
Our search uses 2 scopes, denoting the breadth of what structures the search should look in. These attach specific conditions to the typeahead.

| Scope         | Description           | Condition|
| ------------- |-------------| -----:|
| Current Site      | Information in the current web is searched. | ((ContentType=Item PageDataSiteId:_[web id]_)<br/>OR<br/>(ContentType<>Item WebId:_[web id]_))|
| Entire System      | Information in the entire site collection is searched.|   SPSiteURL:{SiteCollectionURL} |


