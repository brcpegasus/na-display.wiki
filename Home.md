# NA-display

This little project is intended to enable older devices like an Apple iPod 2nd Gen. to act like a display for a Netatmo weather station.

The following scenario:
* Netatmo station is setup and running.
* Some outdated device is still functional but there is no app from Netatmo to display temperature or something like this. Or the displayed information from the app does not fit to the personal requirements (e.g. to small fonts).
* The outdated device is capable to display a web page and to perform a refresh regularly (e.g. by Meta-refresh tag).

The following steps need to be done:

1. Create an app at https://dev.netatmo.com/

2. Enter credentials at class de.stephanus.netatmo.controller.NetAtmoIntegrator --> Method authenticate/refreshAuthentication.

3. Compile and deploy application at a running Java application server which is reachable by the device (e.g. on an Rasperry Pi in the local area network).

4. Open page http://<server host>/na-display/index.jsp on the device.

5. Page will be reloaded every 5 minutes (unless you change the intervall in the JSP-file). In the documentation there is a hint that the weather station is updating the data at the Netatmo-servers only every 10 minutes, so shorter intervalls are not usefull.

Possibly it helps others too that buy this interesting weather station but need a display for it.