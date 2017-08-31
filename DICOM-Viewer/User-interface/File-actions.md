Several actions can be performed over one currently opened loaded file or multiple currently selected files. Files can be selected via the [LOADED](https://milung.visualstudio.com/SDA-PwaDicomViewer/_wiki?pagePath=%2FDICOM-Viewer%2FUser-interface%2FComponents%2FLoaded) tab of the sidebar on the right, and actions can be accessed and performed either from the _Loaded_ tab's  _'Select action...'_ button, or the _Navigation_ component in the upper left part of the screen. Available actions are as follows:

![image.png](.attachments/image-61408222-ffbb-486d-a716-865f475f3d77.png)            ![image.png](.attachments/image-7d79715e-548a-45f9-8e79-329da607aa1c.png)

## **1. Export selected files**
This option allows the user to export all selected files in the form of a dicom file, an image (or a series of images, in case of a multiframe file) or an excel spreadsheet. Selecting this option opens the following dialog window: 
![image.png](.attachments/image-009d4bc8-ab8d-44f8-bb71-56e45fe93d61.png)
Use the checkboxes to determine in what format the files are downloaded:
- **Image** - a _.png_ image, or a zip archive of _.png_ images
- **Tags** - an _.xlsx_ file containing the same table data as the ones seen in the [TAGS](https://milung.visualstudio.com/SDA-PwaDicomViewer/_wiki?pagePath=%2FDICOM-Viewer%2FUser-interface%2FComponents%2FTags) component
- **Dicom** - a _.dcm_ file

In case of exporting multiple files, or a single file in multiple formats, all output files are compressed into a zip archive before being offered for download. Clicking on the export button on the bottom right side of the dialog window instantly downloads the file(s).

## **2. Save selected files**
The Save action stores the selected files in the local application's index database. These files will be remembered even after they are replaced, edited or removed from the list of loaded files. Files must have unique names, when being saved, otherwise the currently saved file of such name can be either rewritten, or not saved at all. Saved files can be viewed, re-loaded or deleted from the application at any time via the [SAVED](https://milung.visualstudio.com/SDA-PwaDicomViewer/_wiki?pagePath=%2FDICOM-Viewer%2FUser-interface%2FComponents%2FSaved) tab of the sidebar. 

## **3. Compare selected files** 
This action enables the tag viewer's comparison mode, showing differences between two files. Selecting this option is enabled only if exactly 2 files are selected. More about file comparison can be found [here](https://milung.visualstudio.com/SDA-PwaDicomViewer/_wiki?pagePath=%2FDICOM-Viewer%2FUser-interface%2FComparing-files).

## **4. Unload selected files**
This option, as its name implies, does nothing other than remove the selected files from the list of loaded files. No other parts of the application are affected. A single file can be unloaded by clicking the red X at file's name in the [LOADED](https://milung.visualstudio.com/SDA-PwaDicomViewer/_wiki?pagePath=%2FDICOM-Viewer%2FUser-interface%2FComponents%2FLoaded) tab.