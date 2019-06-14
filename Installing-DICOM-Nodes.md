# Installing DICOM Nodes
This section breifly explains how to install the DICOM nodes to your Houdini environment. The DICOM nodes are dependent on [numpy](https://www.numpy.org/) and [pydicom](https://pydicom.github.io/pydicom/stable/index.html), installation instructions for these modules can be found [here](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki/Pre-Requisites). 

## Installation from explorer
To make the DICOM nodes available in any Houdini project, simply move the DICOM.hdanc file to your `C:\Users\<user>\Documents\houdiniX.X\otls` folder. If you only want the DICOM nodes to be available from a single Houdini project, see the "Installation from Houdini" section below.

## Installation from Houdini
1. Download the DICOM.hdanc file. This package contains all of the, custom nodes for importing and manipulating the DICOM files.

2. Open a new Houdini scene and navigate to:
`File > Import > Houdini Digital Asset`

3. Select "DICOM.hdanc" from the file selection interface

4. If you want the nodes to be available exclusively in the current file, select `Current HIP File Only`, otherwise if you want the nodes to be available in any Houdini project, select `Scanned Asset Library Directories`.


> **NOTE:** It is important that you do not delete the DICOM.hdanc file after importation and implementation. Doing so will cause your Houdini project to crash and potentially become corrupt.

