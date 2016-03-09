# Repairing Defects in a Model

Unfortunately, not every model we scan has a perfect surface. Often there are small irregularities such as divots or undercuts that require touching up.  Note, this is not for repair of holes or "topological" mesh defects, this is for physical defects which have been reproduced in a scan!

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Intro.png)

## Sculpt  Mode
Sculpt mode allows you to freely change the shape of objects in Blender.  Think of it as the digital equivalent of wax, blockout resin, knife, carver and lab burs all in one.  Sculpt mode can be accessed form the small enum property box at the bottom of the 3d view (green arrow).  Sculpting tools are contained in the tools tab from the panel on the left (green box).  Here I have collapsed all the sub-panels so we can see them.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Sculpt%20Mode.png)

For a more comprehensive description of sculpting (because, it is a deep subject), see these links,  from here, we will cover just what is needed for fixing undercuts and defects, and rounding sharp features.

[Blender Wiki Sculpting](https://www.blender.org/manual/painting_sculpting/sculpting/introduction.html)
[CG Cookie Sculpt Tutorial](https://cgcookie.com/course/art-of-sculpting)
[CG Cookie Sculpt Tutorial2](https://cgcookie.com/course/fundamentals-of-digital-sculpting)

## Enable Dynamic Topology
For deep defects, dynamic topology allows Blender to add in and remove triangles as needed to preserve detail in the model.  This is very useful for fixing mesh defects.  Note:  Dynamic Topology should not be used on any prosthetic objects until the final stage of editing (right before export).  Click the "enable dyntopo" button.  The panel will then look like the image on the right
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/dyntopo.png)

##Disable Symmetry Lock
Symmetry lock is very useful for sculpting faces, and in other parts of sculpting, but for this exercise, you never need it.  It is on by default in blender.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Symmetry_Off.png)

##Mask Parts of Mesh
Masking is used to protect parts of the mesh from unintentional editing.  There are two options.  Mask all the areas you want to protect (like margins).  Alternatively you can mask the part you want to edit, and then invert.  I prefer the latter.  In this case, I use the mask to cover the defect, and then invert the mask.

1. First, turn on the mask tool ('M' shortcut in 3d view or menu below).  Select front faces only (green box)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/enable_mask.png)

2. Paint the mask on the area you want to alter, then invert the mask.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/invert_mask.png)

##Sculpt!
Here, I have used the fill brush to fill in a defect.  It takes a little practice.  The brush fills relative to the area of the mesh underneath the brush.  Use smaller brush to fill in smaller creases and defects.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Fill_deepen.png)

In this case, I have used the INFLATE brush to round a sharp edge:
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/inflate_sharp_corners.png)