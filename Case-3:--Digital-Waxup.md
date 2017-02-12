# Diagnostic Waxup
The goal of this case is to get familiar with some more of the Open Dental CAD specific tools. Positioning of teeth, and controlling the shape of teeth.  Later we will use this same case file to create a temporary shell

## Import the Models
We will use a data set which was originally for an occlusal guard.  The bite registration was taken after a deprogrammer was worn and a wax bite registration with approximately 2mm between the teeth.  We will therefore ignore the lower jaw/occlusion for that reason or we can pretend we are going to open the bite to this vertical.

## Rotate and Align the Models, save the .blend file
Like in the previous cases, align the models so that the global axes are aligned with the Blender world axes.  You can also add a nice material to each model.  "lastname_waxup.blend"

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/align_models.gif)

## Plan the Restorations
We will design the anterior 6 teeth.  To simplify this exercise, you can choose to do less teeth.  For example only do the centrals, or the anterior 4, or teeth 11,12,13.  All the same concepts apply.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/plan_restorations.gif)

## Simplify and Reduce the Cast
*  Isolate relevant parts.
Doing this is not 100% necessary, but it will speed up the performance of some functions.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/cast_simplification.gif)

We will borrow again the "Baseplate" and "Metaball" functions to reduce the master cast by 1mm.
First, use the polytrim tool to outline the anterior 6, staying aproximately 1mm away from the ginigval crest.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/trim_anterior.png)

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/meta_baseplate_veneers.gif)

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/waxup_temporary/cast_reduction.gif)


