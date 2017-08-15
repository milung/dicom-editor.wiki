# **Progressive web application of dicom viewer**

Application Dicom viewer is a progressive web application so it can be fully used offline.

### Result of audit by lighthouse.
![result.jpg](.attachments/result-d34dacaf-254e-414f-a7c7-bd1cecd28c7a.jpg)


PWA is implement by service worker implemented in file _**src/service-worker.js**_. This file contains functions **_activate, fetch_** and **_install_** which provides services for storing application shell and static assets to cache. It fulfills all the aspects of progressive web app defined by lighthouse audit except for fast loading on 3G.

### Add to homescreen test
Application was tested on Android devices and it works as expected. It can be added to home screen and fully used as a mobile application also without internet connection.

## Issues
### Errors in console
Application is working offline and online but there are some errors logged in browser console.

With application set to _**Offline**_  we can refresh the page and continue to see site content, even though nothing is coming from the network. After switching to the _**Network panel**_  we can notice in the **_size column_**  that resources are coming from **_Service Worker_**. That's the signal that tells us the Service Worker intercepted the request, and served a response from the cache instead of hitting the network (retrieved from  [https://codelabs.developers.google.com/codelabs/debugging-service-workers/index.html#4]()).

![serviceWorker.jpg](.attachments/serviceWorker-324ac16f-a53e-47bc-a8b9-c3b5b1104968.jpg)

You can notice that there are failed requests (like for a new _**service-worker.js**_). That's totally fine and expected (retrieved from [https://codelabs.developers.google.com/codelabs/debugging-service-workers/index.html#4]()).

