_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **DICOM Invert** Geometry Node
_This node flips the positive and negative values of a non-normalized Volume, or servers as a 1 - function for a normalized volume_

**On This Page**
* Overview

## Overview
***
This node flips the values of a DICOM volume, so that negative values are positive, if the data has not been normalized, or in the case of volumes that have already been normalized, it inverts them by subtracting each value from one, resulting in an inverted distribution of values. 
This node makes it easy to extract geometry of negative spaces in a patients physiology.