_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **DICOM Normalize** Geometry Node
_Scales values from their initial values to a normalized range between 0 and 1_

# **DICOM Denormalize** Geometry Node
_Scales values back from a 0 - 1 range to their initial values_

**On This Page**
* Overview

## Overview
***
> Note: These nodes are combined into one page because they are planned to be combined in a future release

These two nodes provide mirrored functionality. One takes the minimum and maximum values of the array, as stored in its attributes, and scales the values to a range between 0 and 1. Conversely the denormalize node will take values between 0 and 1 and scale them back out to the full range of the data. The nodes will also change the 'normalized' attribute of the geometry to appropriately mark its state. The formulas for these operations are shown below.

Normalize: `new = (current - min)/(max - min)`

Denormalize: `new = current * (max - min) + min`

The reason for doing this it  to allow for better native editing of the data from inside of Houdini, which generally expects normalized values for its operations. As such it is generally recommended that your data is normalized before using tools that come with Houdini. The DICOM nodes that come with this library are designed to detect whether the data is normalized or not and operate successfully in either state.