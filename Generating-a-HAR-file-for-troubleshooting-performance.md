When troubleshooting complex issues, it is sometimes necessary for the Akumina support/product team to obtain additional information about the network requests that are generated in your browser while an issue occurs. There are many variables involved when trying to get to the bottom of a performance issue.  It could be a latency of the sharepoint tenant, there could be an issue with a network connection (firewalls / network route), or it could simply be an issue with the Akumina page lifecycle.

Below are some instructions about how you can easily generate a HAR file using Google Chrome. If you do not already have Google Chrome installed, [please download and install it if at all possible](https://www.google.com/chrome)

*Note: Keep in mind that HAR files contain sensitive data, including content of the pages you downloaded while recording,your cookies, which will allow anyone with the HAR file to impersonate your account, all the information that you submitted while recording*


The following instructions apply to Chrome. [Instructions for Internet Explorer and Firefox](https://toolbox.googleapps.com/apps/har_analyzer/)

To generate the HAR file for Chrome

* Open Google Chrome and go to the page where the issue is occurring.
* From the Chrome menu bar select View > Developer > Developer Tools .
* From the debug panel opens at the bottom of your screen, select the Network tab.
* Look for a round Record button (  Record button ) in the upper left corner of the Network tab, and make sure it is red. If it is grey, click it once to start recording.
* Check the box next to Preserve log .
* Click the Clear button (  Clear button ) to clear out any existing logs from the Network tab.
* Now try to reproduce the issue that you were experiencing before, while the network requests are being recorded.
Once you have reproduced the issue, right click anywhere on the grid of network requests, select Save as HAR with Content , and save the file to your computer.

Send us a link to your HAR file or attach it to your email so that we may analyze it.