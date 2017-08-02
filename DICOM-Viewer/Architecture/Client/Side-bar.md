Each tab is separated by Tab element.
Loaded files tab is represented as ElementOfSelectableList, where each file can be selected. Compare button 

Recent files tab is represented as simple List, where one ListItem is one file, clicking a file calls function selectCurrentFileFromRecentFile which sets currently loaded file.

Saved files tab is represented as ElementOfDeletableList, because each file can be deleted by pressing a button and files are added through Save current file button.

One popup dialog is called upon deletion from saved tab or overwrite action in the saved tab.

SideBar class with it's dependent classes
![SideBarClassDiagram.jpg](.attachments/SideBarClassDiagram-47cd1cf8-37b1-493a-96c5-d747bb2a6b9f.jpg)