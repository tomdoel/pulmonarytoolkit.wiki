Version 0.7 adds a number of significant features and bug fixes. Additionally, there is significant refactoring of the framework. The APIs have not changed so the framework changes should be invisible to most users; however if you have made any customisations you may need to be aware of changes.

# Upgrading
In most cases you can just upgrade the source code from a previous version to the new version and restart ptk.

If you experience problems, first try restarting Matlab, as a number of classes have changed disk location and this can make Matlab unhappy.

You can use the new `PTKUtils` class to fix some issues if you continue to encounter problems; see below.

# New features

## Support for new file formats

PTK can now import files from Dicom, MetaIO (mhd/mha/raw), Nifti, Analyze and a number of other formats. Some of this support is experimental and in some cases the orientations may be incorrect. 

# Manual segmentations

You can create and edit manual (user-created) segmentations. A list of manual segmentations is shown on the Segment tab. Press the + button to create a new one. Use the Correct tab to edit the segmentation using the same interactive tools that are used to correct automatic segmentations.
 * The paint tool paints a sphere of a given label colour. You can select any colour 0-255 using the colour buttons or the custom label number edit box. Zero erases the colours. You can change the size of the sphere using the slider. A toggle button allows you to toggle whether the paint tool will paint over any voxels, or only change existing coloured voxels.
 * The boundary tool allows you to shift (in 3D) a boundary between two colours. Click on a point near an existing boundary and the boundary will shift in 3D to match that point.

You can export and import manual segmentations. You can also access them from your own code using the Dataset API.

The analyse tab now has a button which will run lung analysis over all regions you have created in the manual segmentations.

# Internal, framework and API changes

## Much of the framework has been rewritten as part of a new generalised imaging and modelling framework 'MIM'. As a result many classes have moved and changed name. If you were using a library file or class 'PTKxxxx' that is now missing, check the External/mim folder for a corresponding file called 'MIMxxxx'.

