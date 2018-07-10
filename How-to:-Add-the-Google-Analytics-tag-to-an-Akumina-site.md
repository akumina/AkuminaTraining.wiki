## Applies to
Akumina 3.4.0.0 and later

## Introduction

This article explains how to properly add the Google Analytics tag to an Akumina site. 

![Google Analytics](https://akuminadownloads.blob.core.windows.net/wiki/training/images/googleanalytics/Google%20Analytics.png)

## Code
>This code will be placed right after the <HEAD> tag in the master page.

The google analytics code is below; replace *'UA-101111111-1* with your correct identifier.

		<!-- Global site tag (gtag.js) - Google Analytics -->
		<script async="async" src="https://www.googletagmanager.com/gtag/js?id=UA-101111111-1"></script>
		<script>
		  window.dataLayer = window.dataLayer || [];
		  function gtag(){dataLayer.push(arguments);}
		  gtag('js', new Date());
		 
		  gtag('config', 'UA-101111111-1');
		</script>

>Note that we change *async* to include a value, to prevent an error inside SharePoint

    <script async src=

becomes:

    <script async="async" src=

## How to Deploy
1. Identify the current master page used by the site. You can go to [siteurl]/_layouts/15/ChangeSiteMasterPage.aspx and see what is listed for "Site Master Page".
2. Locate the master page in the Master Page Gallery, and download the same. For an Akumina Foundation site, the master page is located at [siteurl]/_catalogs/masterpage/DigitalWorkPlace/digitalworkspace.html
2. Paste the code (witg correct identifier) right after the <HEAD> tag in the master page.
3. Re-upload the updated master page into the master page gallery.
4. Publish the master page to ensure that all users can see it.

## References
* [Google Analytics Help Center](https://support.google.com/analytics/)