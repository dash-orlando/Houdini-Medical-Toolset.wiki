_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **DICOM Padding** Geometry Node
_Creates a border of empty voxels around DICOM data volume_

**On This Page**
* Overview

## Overview
***
Most DICOM information stores information all the way to the edge of the file, and as a result the volume that is created from this data will also store information to the edges of the volume. While this is an accurate representation of the information, when the volume is converted to geometry, it will leave holes where the physiology of the patient is clipped into the view of the scanner that was used. Many operations in Houdini, as well as for any 3D Printer, watertight geometry is required, so in order to work around this limitation, the DICOM Padding nodes, creates a small border around the geometry that simply stores no value to ensure that when geometry is created there will not be any holes.