Version 0.8 adds several features and a number of critical bug fixes. The main change to the APIs is adding support for parameter values. Other APIs have not changed so the framework changes should be invisible to most users; however if you have made any customisations you may need to be aware of changes.

# Upgrading
In most cases you can just upgrade the source code from a previous version to the new version and restart ptk.

If you experience problems, first try restarting Matlab, as a number of classes have changed disk location and this can make Matlab unhappy.

You can use the new `PTKUtils` class to fix some issues if you continue to encounter problems; see below.

# New features

## Parameters

Significant chanegsPlugins can now be called with one or more parameter values. This allows you to vary a parameter and run a plugin multiple times for each parameter value, while being able to cache results for each parameter if desired. Dependency management is handled correctly (i.e. dependencies depend on the specific parameter values provided).

## Export to Nitfi

Now supports exporting to Nifti format

## Support for new file formats

PTK can now import files from Dicom, MetaIO (mhd/mha/raw), Nifti, Analyze and a number of other formats. Some of this support is experimental and in some cases the orientations may be incorrect. 

## Analysis

Improved the analysis pane. Analysis plugins are now hidden when they are not applicable (when the modality is not supported or datasets have not been linked for multi-modal analysis).
