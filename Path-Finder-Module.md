_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **Path Finder** Geometry Node
_A module to determine airway curvature and center line_

**On This Page**
* Overview
* How It Works
* Parameters

## Overview
***
The path finder module is designed to map the curvature of an airway by utilizing a modified space colonization algorithm. This allows for creation of medical devices that can follow the path of a patients airway, no matter how irregular it is, depending on the individual patients pathology. This process was designed and published in a [paper submitted to the Additive Manufacturing Meets Medicine conference in 2019](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki/Use-Cases).
To achieve this effect the node starts by scattering an evenly distributed point cloud inside of the input geometry, which it uses to build a space colonization simulation. using the points around it, it starts solving the average direction of the airway.  Once it has generated the point cloud, it runs a smoothing operation to remove the jagged edges along the curve.

## How It Works
***

### Expected Inputs
This network takes either a volume or geometry information that represents the airway that you want to map

### Outputs
This network will output a curve that represents the center point along the path of the airway.

### Description
Many of the commonly edited parameters are exposed on the main context of the node. These parameters are explained in the parameters section, however more advanced users may want to have more direct access to the the contents of the node. In order to achieve this the node has to be unlocked first, which can be done by right clicking on it and then selecting `Allow Editing of Contents`. From here you can edit any and all of the parameters or nodes in the network.

## Parameters
***
|Parameter|Description|
|---:|:---|
|**Point Scatter - Point Separation**|The distance between each associate point used to solve for the center line|
|**Node Group - Base Group**|The starting point for the solver|
|_**Solver Settings**_|
|**Find Point Radius**| The radius around the node point that will be searched for more associate points|
|**Point Kill Radius**| The radius around the node point that will be searched for points that will be removed from the simulation|
|**Smooth Params - Strength**| The strength of the smoothing effect|
