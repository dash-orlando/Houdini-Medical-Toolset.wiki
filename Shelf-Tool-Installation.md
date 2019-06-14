# Shelf Tool Installation
This repository contains some shelf tools that can be used to automatically perform some operations that are done commonly when working with DICOM data. The definitions for these tools are found in the houdini/toolbar folder under dicom.shelf.

To install these tools you must copy the contents of the Houdini folder to your `C:\Users\<user>\Documents\houdiniX.X` folder. This folder mirrors the directory structure in Houdini's preferences directory, and will put the appropriate modules in their corresponding folder.

To access this shelf inside of Houdini, after opening the software, click the white "+" Icon on top of the toolbar pane, and go to `Shelves > dicom_tools'. This will add the shelf and tools to the main Houdini shelf.

> *NOTE:* These shelf tools make use of the DICOM nodes, if they are not already installed, they will need to be before making use of the tools in this shelf. Installation instructions can be found [here.](https://github.com/pd3d/Houdini-DICOM-Toolset/wiki/Installing-DICOM-Nodes)