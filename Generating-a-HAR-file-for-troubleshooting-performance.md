When troubleshooting complex issues, it is sometimes necessary for the Akumina support/product team to obtain additional information about the network requests that are generated in your browser while an issue occurs. There are many variables involved when trying to get to the bottom of a performance issue.  It could be a latency of the sharepoint tenant, there could be an issue with a network connection (firewalls / network route), or it could simply be an issue with the Akumina page lifecycle.

Below are some instructions about how you can easily generate a HAR file using Google Chrome. If you do not already have Google Chrome installed, [please download and install it if at all possible](https://www.google.com/chrome)

*Note: Keep in mind that HAR files contain sensitive data, including content of the pages you downloaded while recording,your cookies, which will allow anyone with the HAR file to impersonate your account*


## To generate the HAR file for Chrome

* Open Google Chrome and go to the page where the issue is occurring.
* From the Chrome menu bar select View > Developer > Developer Tools .
* From the debug panel opens at the bottom of your screen, select the Network tab.
* Look for a round Record button (  Record button ) in the upper left corner of the Network tab, and make sure it is red. If it is grey, click it once to start recording.
* Check the box next to Preserve log .
* Click the Clear button (  Clear button ) to clear out any existing logs from the Network tab.
* Now try to reproduce the issue that you were experiencing before, while the network requests are being recorded.
Once you have reproduced the issue, right click anywhere on the grid of network requests, select Save as HAR with Content , and save the file to your computer.

## To generate the HAR file for Edge
Edge natively produces HAR files. See detailed instructions in the [Microsoft site](https://www.google.com/url?q=https://docs.microsoft.com/microsoft-edge/f12-devtools-guide/network)

* Open the Network tool in F12 developer tools
* Reproduce the issue
* Export captured traffic as a HAR (CTRL + S)

## To generate the HAR file for Internet Explorer, you will need to use [HttpWatch](https://www.google.com/url?q=http://www.httpwatch.com)

* Download and Install HttpWatch
* Start the HttpWatch capture right before reproducing the behavior you want to study
* Stop the HttpWatch capture right after reproducing the behavior to study
* Export the capture to HAR format

## To generate the HAR file for Firefox (41+)

* Start Firefox Developer Tools in Network mode (Top right menu > Developer > Network, or ctrl-shift-Q)
* Reproduce the issue
* Save the capture by right-clicking on the grid and choosing "Save all as HAR"
*Export the capture to a HAR file

Finally, send the Akumina team a link to your HAR file or attach it to your email so that it can be analyzed