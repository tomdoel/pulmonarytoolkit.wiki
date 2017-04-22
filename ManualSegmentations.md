You can create and edit manual (user-created) segmentations. A list of manual segmentations is shown on the Segment tab. Press the + button to create a new one. Use the Correct tab to edit the segmentation using the same interactive tools that are used to correct automatic segmentations.
 * The paint tool paints a sphere of a given label colour. You can select any colour 0-255 using the colour buttons or the custom label number edit box. Zero erases the colours. You can change the size of the sphere using the slider. A toggle button allows you to toggle whether the paint tool will paint over any voxels, or only change existing coloured voxels.
 * The boundary tool allows you to shift (in 3D) a boundary between two colours. Click on a point near an existing boundary and the boundary will shift in 3D to match that point.

You can export and import manual segmentations. You can also access them from your own code using the Dataset API. You can rename, duplicate or delete segmentations from a menu by right clicking on the segmentation in the list.

The analyse tab has a button which will run lung analysis over all regions you have created in the manual segmentations.
