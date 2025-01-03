It took more time than planned for this release to be ready. This release brings long-wanted features like a map view and is the first release of FOSSWarn, which is funded by NL-Net. As the project is now funded by public money, I want to give you a more in-depth view of what has happened, what challenges we had, and what comes next. 

So first of all: 

## What's new in FOSSWarn 0.8.0? 

The new version brings the following changes: 
- the CAP data structure
- a map view
- an error logger
- preparations for version 1.0.0 for the FOSS Public Alert Server
- thread view of updated alerts
- bug fixes

### CAP data structure
As I started the project, I wasn't aware of the [CAP](https://de.wikipedia.org/wiki/Common_Alerting_Protocol) standard, so I implemented the data structure as I thought would be the best. Later, I noticed that there is CAP and that I should follow this format internally. Also, with the new FPAS infrastructure in mind, I had to rebuild the data structure to follow the cap format. As consequence of the new data structure and to improve the code quality, I also removed the old legacy api which was still used to display all alerts if the option "display all available alerts" was activated. This was replaced by the new API.

### The new map View
This features was on the wish list since the beginning of this project. For a long time, this feature was blocked because I was unsure which OpenStreetMap tiles server (aka. the server that gives you the rendered PNGs with the map on it) I could use without any budget. I got the hint that I could use the official server with their permission. So, I asked and got permission. 

Handling maps and polygons brings some challenges. The first challenge was to implement a dark mode for the map. I realized that the official OSM tile server does not render a dark mode theme for the map. As I did't want to blind all the dark mode users, I had to find a workaround. The workaround was then to manipulate the colors of the PNGs. The best solution was to invert the color by 100%, rotate the hue by 180deg, reduce brightness to 95%, and set contrast to 90%, resulting in the map's current dark theme. Let me know what you think about the color theme.

The next step was to draw the polygons on the map. This required some changes in the existing codes as I had not fetched the geoJson files for every alert before. As I already rebuilt the data structure, I also changed the API logic and also fetched every geoJson file. One side effect was that the speed of API requests decreased a bit. For a handful of places, this isn't noticeable, but the view of all available alerts is significantly slower now. As I expect this feature to be used just out of curiosity, that is manageable.

Polygons also tend to be too detailed, which results in some performance issues. To avoid problems, we use the Douglas Peucker algorithm to reduce the complexity of polygons. This is just the first implementation and will be further improved in the future.

### Error Logger
One feature that makes debugging a lot easier is the new error logger. The error logger is quite simple as it just writes any error thrown into a log file and displays a dialog to the user. The log file is (of couse) locally on your devices. There is no automatic transmission of log informations to a server. However, you can attach the relevant part of the log file if you encounter any error and open an issue on GitHub. This will make it a lot easier to find and fix the error.

### Preparation for FPAS
This version will be the last version with direct support for the Nina-APIs. Starting with version 1.0.0 FOSSWarn will completely switch to our new FOSS Public Alert Server. Volker Krause and I are developing this server, which will feature emergency alerts for over 100 countries and push notifications via unifiedPush. This release already contains a lot of code changes for FPAS, but is not activated in this release yet. One of the preparations that is already visible is the new view to select a place. You can find the dialog as `feature preview` in the development settings. The new view searches with nomination for places and lets the user choose a polygon on the map, which will then be subscribed for. 

### Thread view of updated alerts
FOSSWarn now displays only the latest alert in the overview. If there are any previous alerts, the alert will have an additional icon that leads to a thread view of the current and all previous alerts. Notice: If the previous alert is removed from the server, FOSSWarn will not display it anymore. 


### Bugfixes
This release fixes some bugs. Among others, we fixed: 
- a bug with the read status of alerts. This bug is fixed for now but will require some more changes in the future to create a cleaner solution.  
- in the detailed view of a warning, some tags were challenging to read due to a poor contrast value 


## Team changes
The majority of the work on FOSSWarn is done by myself. But I also have some contributors. Thanks to every weblate contributor who helped translate the app. This release also brings some updated translations.

Previously, [Mats](https://github.com/MatsG23) had helped out with the project. Unfortunately, he doesn't have the time anymore. Thanks for your work.


## Next steps
The next step will be version 1.0.0, with the first stable support for the FOSS Public Alert Server. You can follow the development on [gitlab](https://invent.kde.org/webapps/foss-public-alert-server) or follow the Mastodon [account](https://floss.social/@foss_public_alert_server)
  