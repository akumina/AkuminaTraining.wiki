## Applies to:
All versions

## Overview
Akumina accelerates the implementation of Digital Workplaces, Employee dashboards, Intranets and similar sites. As a solution or technical architect, often we are asked how does a solution using Akumina with SharePoint differ from what would be done inside SharePoint. This article explains that process.

## Approach
We use an approach where we break the solution down into its parts; With these parts we ask specific questions to help us define the solution.

| Area           | Questions |
| -------------  | ------------|
| UI Model       | What values will we show? |
|                | How will we display the data? |
| Business Logic | What are the rules for getting the data? |
| Data           | Where does the data come from? |
|                | How do we get it? |
| Management     | How will it be managed?  |


## Example: Calendar Events
Now let us apply that approach to an example.
![Company Events](http://akumina.com/learningcenter/Content/Resources/Images/InterChange%20Widgets%20Reference%20Guide%20V3.4/Akumina%20Widgets%20Reference%20Guide_12_720x277.png)

The example we will use is a list of company events or dates, with the following requirements:
* Shows a chronologically ordered list of items. 
* For each item, there is a date, title, summary and an optional hyperlink.
* The items shall be from today onward.
* Implement caching on the returned data for performance considerations. 

Translating those requirements into our model, we get the following.

| Area           | Questions | Answers |
| -------------  | ------------| ------------|
| UI Model       | What values will we show? | A list of events, each with a date, title, summary and an optional hyperlink |
|                | How will we display the data? | TBD |
| Business Logic | What are the rules for getting the data? | Event must be today and in the future, sorted by dates. When requested, the data will be put into a timed cache. If the data is requested within the cache time, then the version in the cache shall be returned. |
| Data           | Where does the data come from? | TBD |
|                | How do we get it? | TBD |
| Management     | How will it be managed?  | TBD |

Note, we still have some gaps in our table. We will fill these in the next sections are define the solution in SharePoint, and then compare and contrast with a solution using Akumina.

## Calendar Events: SharePoint Solution
Given the requirements above, we now look to solution inside SharePoint. In our example, we know that we have to store, manage and display our data that provides this capability. We fill out our solution thus:

| Area           | Questions | Answers | Notes |
| -------------  | ------------| ------------| ------------|
| UI Model       | What values will we show? | A list of events, each with a date, title, summary and an optional hyperlink | |
|                | How will we display the data? | Content Search Web Part, List View part, or JavaScript APIs | A control that will query and display the items. This control needs to accept a CAML query, and we will need to format the display. Our options here are 1) A content Search Web Part with a SharePoint display template. 2) A List View part that uses a XSLT to customize the display. 3) or using SharePoint's JavaScript APIs to query and return data, that we will need to format into HTML. |
| Business Logic | What are the rules for getting the data? | Event must be today and in the future, sorted by dates. When requested, the data will be put into a timed cache. If the data is requested within the cache time, then the version in the cache shall be returned. | |
| Data           | Where does the data come from? | Custom List | The custom list that will store the data for the important dates. This list will have columns representing the fields that are required. |
|                | How do we get it? | CAML Query | |
| Management     | How will it be managed?  | Edit directly in SharePoint List | All users will see it. |

>The above solution would not even factor in potential enhancements such as multi lingual, changing the data source to point to an exchange calendar, or have the ability to alter the display depending on location. These additional requirements would add time to the solution.

## Calendar Events: Akumina Solution
We now contrast that with the solution inside SharePoint using the Akumina frameworks.

| Area           | Questions | Answers | Notes |
| -------------  | ------------| ------------| ------------|
| UI Model       | What values will we show? | A list of events, each with a date, title, summary and an optional hyperlink | |
|                | How will we display the data? | Important Dates widget | An out of the box Akumina widget that will display the list of dates either from a custom list. |
| Business Logic | What are the rules for getting the data? | Event must be today and in the future, sorted by dates. When requested, the data will be put into a timed cache. If the data is requested within the cache time, then the version in the cache shall be returned. | |
| Data           | Where does the data come from? | Custom List | The custom list that will store the data for the important dates. This list will have columns representing the fields that are required. |
|                | How do we get it? | CAML Query | |
| Management     | How will it be managed?  | AppManager App | Only relevant personas will see and interact with it. |


> This recommended solution utilizes a subset of Akumina's pre-built functionality that organizations can leverage to accelerate the overall deployment of solutions across Office 365 and SharePoint.

## Comparison
From the table below, you can see that the overall structure of the solution is roughly the same, the difference is in the solutions used to meet the requirements, and the ability of the solution to be changed and extended over time.

| Item    | SharePoint               | Akumina  | Note|
| ------------- |---------------------| ------------|------------|
| Data Storage   | Custom List             | Custom List         | Solution is the same. With Akumina, the list is or can be deployed automatically as part of a site creator package. |
| Management   | Custom view inside SharePoint list             | App inside Akumina AppManager         | With Akumina, the user sees a persona based authoring environment, and is not forced to navigate inside SharePoint to find the information they are looking to edit. Editing also can occur via the front end, without having to leave the context of the site. |
| Display   | Content Search Web Part, List View part, or JavaScript APIs             | Important Dates widget         | With Akumina, no coding needs to occur, just set the configuration. Furthermore, widget packaging allows existing functionality to be easily reused.  |

## References
For more information see the following:
* [Important Dates Widget](http://akumina.com/learningcenter/Content/WG/WRGImpDates.htm)
