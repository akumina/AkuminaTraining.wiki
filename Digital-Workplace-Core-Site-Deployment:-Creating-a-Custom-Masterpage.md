## Overview

## Framework links in the Masterpage
What enables a Masterpage to to support the Akumina Framework are a series of script links to the files that support the Framework Architecture. They are as follows:
```html
<!-- DIGITALWORKPLACE JS FILES -->
    <!--MS:<SharePoint:ScriptLink ID="ScriptLink1099" Name="~sitecollection/Style Library/DigitalWorkPlace/js/digitalworkplace.vendor.min.js" runat="server">-->
    <!--ME:</SharePoint:ScriptLink>-->
    <!--MS:<SharePoint:ScriptLink ID="ScriptLink103" Name="~sitecollection/Style Library/DigitalWorkPlace/js/digitalworkplace.vendor-nomin.js" runat="server">-->
    <!--ME:</SharePoint:ScriptLink>-->
    <!--MS:<SharePoint:ScriptLink ID="ScriptLink1098" Name="~sitecollection/Style Library/DigitalWorkPlace/js/digitalworkplace.min.js" runat="server">-->
    <!--ME:</SharePoint:ScriptLink>-->
    <!--MS:<SharePoint:ScriptLink ID="ScriptLink10943" Name="~sitecollection/Style Library/DigitalWorkPlace/js/digitalworkplace.custom.js" runat="server">-->
    <!--ME:</SharePoint:ScriptLink>-->
    <!--MS:<SharePoint:CssRegistration ID="CssRegistration1" Name="&#60;% $SPUrl:~sitecollection/Style Library/DigitalWorkPlace/css/digitalworkplace.css %&#62;" runat="server">-->
    <!--ME:</SharePoint:CssRegistration>-->
    <!--MS:<SharePoint:CssRegistration ID="CssRegistration3" Name="&#60;% $SPUrl:~sitecollection/Style Library/DigitalWorkPlace/css/digitalworkplace.custom.css %&#62;" runat="server">-->
    <!--ME:</SharePoint:CssRegistration>-->
```

When making Masterpage edits **do not** remove any of these links. They are required for the Akumina Framework to work on a site.

### Note for Custom Masterpages in IE
Internet Explorer requires the following ```<meta>``` tags between the ```<head></head>``` tags of your masterpage in order to load properly. _Do not remove these._
```html
<meta http-equiv="x-ua-compatible" content="ie=edge" />
<meta http-equiv="X-UA-Compatible" content="IE=10" />
```

## Walkthrough

### Finding the Deployed Masterpage
<insert image of file location here>

### Making Edits
Edit the masterpage to add elements to the site that you want to appear universally across your site. Common examples of masterpage additions are:
* Embedding an image within the markup to act as a site logo
* Adding markup to create customized headers and footers on the page
* Adding wrapping the page in markup that allows styling of the page
* Embedding widget snippets within the page. A Quicklinks widget for the main menu is very common.

In this example we will just add the ```<h1 class="my-custom-h1">This is My Custom Masterpage!</h1>``` header to our site.
```html
<div id="s4-workspace">
            <div id="s4-bodyContainer">
                <div class="ak-page-outer">
		<h1 class="my-custom-h1">This is My Custom Masterpage!</h1>
                    <div class="ak-page-container">
                        <div class="ak-page-wrapper">
                            <!--CS: Start PlaceHolderMain Snippet-->
                            <!--SPM:<%@Register Tagprefix="SharePoint" Namespace="Microsoft.SharePoint.WebControls" Assembly="Microsoft.SharePoint, Version=16.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c"%>-->
                            <!--MS:<SharePoint:AjaxDelta ID="DeltaPlaceHolderMain" IsMainContent="true" runat="server">-->
                                <!--MS:<asp:ContentPlaceHolder ID="PlaceHolderMain" runat="server">-->
                                <!--ME:</asp:ContentPlaceHolder>-->
                            <!--ME:</SharePoint:AjaxDelta>-->
                            <!--CE: End PlaceHolderMain Snippet-->
                        </div>
                    </div>
                </div>
            </div>
        </div>
```

After edits are made, save your file as **my-custom.html**

### Uploading your Masterpage
Navigate back to the DigitalWorkplaceCore Folder of the Masterpage gallery. Click **Files** on the top ribbon, then click **Upload Document**.
<insert image here>

In the following popup, select the **my-custom.html** file from your local storage. Click **OK**.

On the following popup, ensure your Content Type is **Html Master Page**
<insert image here>

and the **Associated File** checkbox is selected.
<insert image here>

Click **Save**.

### Verifying your Masterpage is compliant

### Setting the Masterpage