Dicom Viewer allows to edit a file. 
Tags can be: 
1. edited
2. removed
3. added

**1. Editing**
A tag can be edited by clicking on the pencil at the beginning of the tag. The value has to match VR and vice-versa; the question mark under the line provides info about the acceptable format. Editing can be canceled by clicking the X or saved either by pressing enter or by clicking the green check-mark.
Tags within sequences can be edited, as well.

// obrazok

**2. Removing**
A tag can be removed by clicking on the bin at the beginning of the tag. By clicking on the bin at a sequence (SQ) tag, the whole sequence with its sub-tags is removed.

// obrazok

**3. Adding**
A tag can be added by clicking on the **_ADD TAGS_** and filling the required fields. All new tags are shown at the bottom of the table. The tag is added to the dicom file near similar tags. _(Dicom Viewer doesn't provide this functionality within sequences.)_

// obrazok(y)

If a file has been changed,  an asterisk is shown by its name in the loaded files tab. All changes in not-saved files are lost after a refresh.

// obrazok
The changes are applied to the dicom file after saving the file into the application (by clicking **_SAVE_** button).