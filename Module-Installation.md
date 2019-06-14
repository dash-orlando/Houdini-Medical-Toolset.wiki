# Module Installation

This repository has two optional modules that contain sub-networks for automatically processing segmentation of airways, and for finding said airways curvature.

The modules are contained in the Shrinkwrap.hda and the PathFinding.hda files respectively. The instructions for installing each module is the same, so in the instructions the modules are referred to as "the module".

## Installation from explorer
To make the module available in any Houdini project, simply move the module file to your `C:\Users\<user>\Documents\houdiniX.X\otls` folder. If you only want the module to be available from a single Houdini project, see the "Installation from Houdini" section below.

## Installation from Houdini
1. Download the module file. 

2. Open a new Houdini scene and navigate to:
`File > Import > Houdini Digital Asset`

3. Select the module from the file selection interface

4. If you want the module to be available exclusively in the current file, select `Current HIP File Only`, otherwise if you want the module to be available in any Houdini project, select `Scanned Asset Library Directories`.


> **NOTE:** It is important that you do not delete the module file after importation and implementation. Doing so will cause your Houdini project to crash and potentially become corrupt.

