# Architecture
DICOM Viewer is a progressive web application, developed using typescript and react.js. The basic architecture of our application is composed of a server side that hosts all DICOM data that need to be stored, and a client side where the entirety of the application's business logic is implemented. Since the server's only purpose is simple data storage, most of this chapter is devoted to the client.

## Client
The client side of our application renders the website using ReactDOM. The architecture of the website is composed of several smaller components. At the core of our application lies an application state reducer, which contains and manages the general state of the application. Different components of the website are subscribed to said reducer, and are notified whenever an important change happens within the application state. When a component is updated and a value in its own internal state changes, it is re-rendered using the new data. 

![image.png](.attachments/image-5f13e88d-13f2-4d6a-9d14-a49c6ccd61bb.png)

The top-level component is the _App_, inside which all the other components are nested. The _App_ represents the basic layout of our website, as well as the navigation bar. The different items of the main navigation bar are represented by the _MainView_ and _SideBar_ components. These are wrapped in a _DropZone_ component that handles drag&drop events. The _MainView_ enables switching between tag view and image view, each handled by their respective components: _TagViewer_ and _ImageViewer_. The _SideBar_ allows for browsing the recently loaded files, viewing all the currently loaded files, and selecting up to 2 files for comparison. 


![Untitled Diagram.jpg](.attachments/Untitled-Diagram-a43f9c9d-9cda-4500-a7dc-17fcaed4542b.jpg)