### Installation 

* Download and install [openScad](https://openscad.org/downloads.html)
* Download STEMFIE-X library from github (directory **\lib**) 

### Check your installation

* Write and save simple program in openScad environment

```
include <../lib/stemfie-x.scad>   // check path to STEMFIE-X library
beam_block([2,2,2]);              // beam_block - module (function) from library 
```
* **Save** program in your **\work** directory
* Press F5
* If your installation is correct, you should see the basic STEMFIE-X block in the program viewer

 <img src="/pfabo/STEMFIE-X/blob/main/doc-sk/img/test.png" width="500" >


### 3D Print

* In openSCAD pres F6 - final rendering
* Export your design as **stl** file
* Proceed as usual when printing another stl file (slicer, gcode generator ...)   



 
