_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **Shrinkwrap** Geometry Node
_Designed to filter out airway from patient geometry_

**On This Page**
* Overview
* How It Works
* Parameters

## Overview
***
This node contains a subnetwork of houdini nodes, designed to segment out the airway passage if given patient geometry. This process was designed and published in a [paper submitted to the Additive Manufacturing Meets Medicine conference in 2019](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki/Use-Cases). This subnetwork will clean off any irregular surface features from the patient geometry, then create a close-fitting shell around the source geometry, then subtracts the two to extract the negative space. 

## How It Works
***

### Expected Inputs
The node takes one input, which is the geometry of a patient's bust. 

### Outputs
The node has two outputs. 
Output 0 is the segmented airway, and the result of the entire subnetwork. 
Output 1 is the base SDF VDB created for the segmentation.

### Description
Many of the commonly edited parameters are exposed on the main context of the node. These parameters are explained in the parameters section, however more advanced users may want to have more direct access to the the contents of the node. In order to achieve this the node has to be unlocked first, which can be done by right clicking on it and then selecting `Allow Editing of Contents`. From here you can edit any and all of the parameters or nodes in the network.

## Parameters
***
This node parameters from a selection of some commonly edited values on nodes in the subnetwork. Each section is labeled by which node the parameters refer to.

|Parameter|Description|
|---:|:---|
|**SDF Settings - Voxel Size**|The size (in m) of a single voxel|
|**Erode Settings - Offset**|The distance to erode the base VDB to remove up surface features|
|**Delete Floating Pieces - Group**| The Group or groups that contains the base patient geometry, without any floating pieces|
|**Dilate Settings - Offset**|The distance to dilate the base VDB to create a closed shell around the patient's geometry|
|**Shrinkwrap Settings - scale**|Changes how tight the wrap is on the source geometry|
|**Select Airway Settings - Group**|The group or groups that contains the segmented airway|