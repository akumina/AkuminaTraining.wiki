#Accessing a List from a Different Site
##Screenshot
<insert image here>
##How to Deploy
1. In the Management Apps tab of Interchange, click on SiteCreator. Select Digital Workplace Department Site. Create your subsite with the values in the Subsite section of this document. Click ‘Deploy All’.
2. Create the Sample_AK list within your newly created ‘Sample’ subsite. The Sample_AK list will need an additional text field called ‘Value’
3. Download digitalworkplace.custom.js from the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
4. Paste the Customdataload Callback within digitalworkplace.custom.js
5. Upload the updated digitalworkplace.custom.js to the “/Style Library/DigitalWorkplace/JS” folder within SharePoint
6. ***Only if you have not completed the Hello World example on this site:*** In the Management Apps tab of Interchange, click on the View Manager. Click “Add New”. In the left pane navigate to “/DigitalWorkplace/Content/Templates/” for the folder path. Click “Choose File”, navigate to your custom template (ListItems.html). Click “Save”. 
7. ***Only if you have not completed the Hello World example on this site:*** In the Management Apps tab of Interchange, click on the Widget Manager app. Then in the list of Widgets find the GenericList widget. Click Edit. Add our newly added templates to the WidgetViews field. Refer to the values in the Widget Manager – Widget Definition section 
8. In the Manage Widgets window, find the GenericList widget and click its ‘View Instances’ button. Then click on ‘Add New’. Create your widget instance with the values in the Widget Manager – Widget Instance section. Click Save & Exit
9. Copy the Widget Snippet of your Widget Instance.
10. Paste the snippet into a Content Editor Web Part on a page within your root Digital Workplace site. Publish the page.
11. Flush your cache by clicking on the Akumina icon in the left rail, clicking the refresh icon, then clicking “Refresh All Cache”
12. Refresh the page. You will see your widget displaying items from Sample_AK
