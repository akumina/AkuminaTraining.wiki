## Applies to
Digital Workplace 3.3.0.0 and later

## Overview
Akumina Widgets can work with any custom SharePoint site as long as the following prerequisites are completed:
### Akumina Framework JS Files are in the Style Library
The following JS files need to be uploaded to the path **~sitecollection/Style Library/DigitalWorkplace/js/**
* digitalworkplace.vendor.min.js
* digitalworkplace.vendor-nomin.js
* digitalworkplace.min.js
* digitalworkplace.shippedsite.min.js
* digitalworkplace.custom.js

### Akumina Framework CSS Files are in the Style Library
The following CSS files need to be uploaded to the path **~sitecollection/Style Library/DigitalWorkplace/css/**
* digitalworkplace.css
* digitalworkplace.custom.css

### Akumina Framework References are in the MasterPage
The following block of references needs to be pasted between the ```</head>``` and ```<body>``` tags of your masterpage
```html
<!--MS:<SharePoint:ScriptLink ID="ScriptLink1000" Name="~sitecollection/_layouts/15/MicrosoftAjax.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!-- DIGITALWORKPLACE JS FILES -->
<!--MS:<SharePoint:ScriptLink ID="ScriptLink1099" Name="~sitecollection/Style Library/DigitalWorkplace/js/digitalworkplace.vendor.min.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!--MS:<SharePoint:ScriptLink ID="ScriptLink103" Name="~sitecollection/Style Library/DigitalWorkplace/js/digitalworkplace.vendor-nomin.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!--MS:<SharePoint:ScriptLink ID="ScriptLink1098" Name="~sitecollection/Style Library/DigitalWorkplace/js/digitalworkplace.min.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!--MS:<SharePoint:ScriptLink ID="ScriptLink10942" Name="~sitecollection/Style Library/DigitalWorkplace/js/digitalworkplace.shippedsite.min.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!--MS:<SharePoint:ScriptLink ID="ScriptLink10943" Name="~sitecollection/Style Library/DigitalWorkplace/js/digitalworkplace.custom.js" runat="server">-->
<!--ME:</SharePoint:ScriptLink>-->
<!--MS:<SharePoint:CssRegistration ID="CssRegistration1" Name="&#60;% $SPUrl:~sitecollection/Style Library/DigitalWorkplace/css/digitalworkplace.css %&#62;" runat="server">-->
<!--ME:</SharePoint:CssRegistration>-->
<!--MS:<SharePoint:CssRegistration ID="CssRegistration3" Name="&#60;% $SPUrl:~sitecollection/Style Library/DigitalWorkplace/css/digitalworkplace.custom.css %&#62;" runat="server">-->
<!--ME:</SharePoint:CssRegistration>-->
```

