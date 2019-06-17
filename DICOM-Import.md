_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki)_
# **DICOM Import** Geometry Node
_Creates a Houdini volume from a stack of DICOM data_

**On This Page**
* Overview
* Parameters

## Overview
***
The DICOM Import node is often the source for your Geometry context. It takes an input parameter, either a .npy file or a folder containing a set of .dcm images, and returns a Houdini volume where each voxel contains a single HU value at that location in space based on the DICOM information provided. 

The volume is imported at real size using the pixel spacing attributes, and the slice thickness attributes to build the scale for the volume. 
> Note: this means that if those attributes are not set, or incorrectly set, importation may have some scale issues that will have to be manually adjusted.

The node also sets a series of detail attributes that are used to drive further nodes, a full description is below.

|Attribute|Value|Description|
|---|---|---|
|Maximum Density|Float|Highest value (in Hounsfeld Units) in the data|
|Minimum Density|Float|Lowest value (in Hounsfeld Units) in  the data|
|Normalized|Switch|A 0 or 1 value storing whether or not the data has been normalized|
|Orientation|Vector 6|6 float values storing the patients orientation|
|Pixel Columns|Int|The number of data points in the X dimension of each .dcm file|
|Pixel Rows|Int|The number of data points in the Y dimension of each .dcm file|
|Pixel Spacing|Vector 2|Two floats determining the measured distance between the center point of each pixel in mm|
|Slice Thickness|Float|The measured distance between each .dcm file in mm|



## Parameters
***
|Parameter|Description|
| ---:|:---|
|**Numpy Array**| The location of a .npy file that contains a 3D array of HU values|
|**Dicom Stack**| The location of a folder that contains a set of .dcm files that contains a single scan|
|**Use New Dicom Stack**| A checkbox determining whether to use the Numpy array parameter, or the Dicom Stack parameter to create the new volume|
|**Volume Uniform Scale**|A scale factor for adjusting the size of the volume on import|


