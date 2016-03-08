# Repairing Defects in a Model

Unfortunately, not every model we scan has a perfect surface. Often there are small irregularities such as divots or undercuts that require touching up.  Note, this is not for repair of holes or "topological" mesh defects, this is for physical defects which have been reproduced in a scan!

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Intro.png)

## Sculpt  Mode
Sculpt mode allows you to freely change the shape of objects in Blender.  Think of it as the digital equivalent of wax, blockout resin, knife, carver and lab burs all in one.  Sculpt mode can be accessed form the small enum property box at the bottom of the 3d view (green arrow).  Sculpting tools are contained in the tools tab from the panel on the left (green box).  Here I have collapsed all the sub-panels so we can see them.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Model%20Repair/Sculpt%20Mode.png)

## Dynamic Topology
For deep defects, dynamic topology allows Blender to add in and remove triangles as needed to preserve detail in the model.  This is very useful for fixing mesh defects.  Note:  Dynamic Topology should not be used on any prosthetic objects until the final stage of editing (right before export).
