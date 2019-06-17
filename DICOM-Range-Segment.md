_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **DICOM Range Segment** Geometry Node
_Filter out values outside of a specified range_

**On This Page**
* Overview
    * Presets
* Parameters

## Overview
***
This node offers a simple way to segment DICOM data based on a range of HU values. With this node you can either use a custom range of values to filter by, or use one of a series of preset values, which have common values for some frequently segmented tissue types. Any values outside of the specified range will be set to an arbitrarily low value to signify that it should not be considered in future operations. 

### Presets
_all values are listed in Hounsfeld Units_

|Preset|Low Value|High Value|
|---|---|---|
|Airway|-3000|0|
|Bone|300|1900|
|Fat|-120|90|
|Water|-1|1|
|Muscle|20|40|
|White Matter|20|30|
|Grey Matter|37|45|
|Blood|13|75|

## Parameters
***
|Parameter|Description|
|---:|:---|
|**Voxel Scale**|A range between which voxels will not be removed from the scan|
|**Presets**|A dropdown list of tissue that has an associated range of values that can be used for segmentation as an alternative to manually entering values|
|**Use Default Values**|A checkbox to switch between using the custom scale and the preset scales.|