# Framework Integration Points
Use the following table to help guide your training in the Akumina Framework.

|**Name**      |**Example**     |**Description**      |
|------------|----------------------------|------------------------------------------------------------------------|
|Site Creator| You want to use the Site Creator to deploy custom branding | Use a custom site definition to deploy to a site. See: [Site Creator: Custom Site Definition Components](https://github.com/akumina/AkuminaTraining/wiki/Site-Creator:-Custom-Site-Definition-Components)|
|Site Creator| You want to use the Site Creator to build custom subsites | Use a custom site definition with the CreateSubsite step to deploy a new subsite. See: Link to Article(TBD)|
|Site Creator| You want to use the Site Creator to provision a custom list to the a site | Create your list within your site definition's list.xml. See: [Site Creator: Custom Site Definition XML](https://github.com/akumina/AkuminaTraining/wiki/Site-Creator:-Custom-Site-Definition-XML)|
|People Fetcher| For the people directory, you want to use user information from an XML file. | Use a custom people fetcher to ingest user information from an external source. See: Link to Article(TBD) |
|Page life cycle| You want to add in a step to the page lifecycle to alter the user context| Create a custom step that accessing the UserContext Object. See: [Page Life Cycle: Accessing UserContext](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-UserContext)|
|Page life cycle| You want to add in a step that grabs data from a list in SharePoint| Create a custom step that queries a SharePoint list. See: [Page Life Cycle: Accessing a List](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Accessing-a-List)|
|Page life cycle| You want to add additional markup to your page| Create a custom step loads your html while the page loads. See: [Page Life Cycle: Appending Additional Markup](https://github.com/akumina/AkuminaTraining/wiki/Page-Life-Cycle:-Appending-Additional-Markup)|
|Custom Widget| You want to create a widget that renders third party data on your site| Create a Custom Widget. See: [Building a Custom Widget: Stock Ticker Widget](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Custom-Widget:-Stock-Ticker-Widget)|
|Generic List Control Widget| You want to create a widget that renders data from a SharePoint list on your site| Create a Generic List Control Widget. See: [Building A Generic List Control Widget](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Generic-List-Control-Widget)|
|Customdataload Callback| You want a widget that renders data from a SharePoint list on a different site| Create a Generic List control with a customdataload callback. See: [Building A Customdataload Callback: Accessing a List from a Different Site](https://github.com/akumina/AkuminaTraining/wiki/Building-A-Customdataload-Callback:-Accessing-a-List-from-a-Different-Site)|
|Eventing| You want to set your create a widget that listens to a custom event. | Publish a custom event and subscribe your widget to it. See: [Eventing: Overview](https://github.com/akumina/AkuminaTraining/wiki/Eventing:-Overview)|
|Upgrading Widget Snippets| You have recently upgraded from 3.3.16.11.17 or below and want to connect your widgets to the widget manager| Transfer the information from your old widget snippets to Widget Instances inside of the Widget Manager. See: [Upgrading Widget Snippets: Updating an OOB Widget Snippet](https://github.com/akumina/AkuminaTraining/wiki/Upgrading-Widget-Snippets:-Updating-an-OOB-Widget-Snippet)|
|Widget Development| You want to create a new widget for your site. | Decide on the best approach. See: [Widget Development Process: Widget Decision Tree](https://github.com/akumina/AkuminaTraining/wiki/Widget-Development-Process:-Widget-Decision-Tree)|
|Widget Manager| You want to add a widget to a page. | Copy and paste the snippet from the Widget Manager. See: [Widget Manager: Adding an Existing Widget to a Page](https://github.com/akumina/AkuminaTraining/wiki/Widget-Manager:-Adding-an-Existing-Widget-to-a-Page)|
|Widget Manager| You want to create a custom view for a widget. | Create your {{Mustache}} template and assign it to your custom widget. See: [Widget Manager: Creating a Custom View for an Existing Widget](https://github.com/akumina/AkuminaTraining/wiki/Widget-Manager:-Creating-a-Custom-View-for-an-Existing-Widget)|
|Multilingual| You want your site to available in different languages. | Use Multilingual Tokens in your Views. [See Multilingual tokens](https://github.com/akumina/AkuminaTraining/wiki/Multilingual-tokens)|
|Search control| You want to customize how Search works on your site. | Customize the Digital Workplace Search Control. See: Link to Article(TBD)|
|Theming| You want to customize the theme of your site. | Create a new theme.css file and upload it to the site. See: Link to Article(TBD)|
|Theming| You want to change the icons on the Rail Widget. | Add a new font-awesome icon to your css. See Link to Article(TBD)|
|Interchange App SDK| You want to create a custom Content App within InterChange. | Use the Interchange App SDK to create an app. See Link to Article(TBD)|
|CAML Query Helper| You want to create a custom query to retrieve list items for your widget. | Use the JSOM API helper Akumina.Digispace.Data.Sharepoint.GetList. [See CAML Query Builder](https://github.com/akumina/AkuminaTraining/wiki/CAML-Query-Builder)|


