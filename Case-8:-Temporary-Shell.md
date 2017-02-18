# Temporary Shell
There are several ways I have played with this process in the past.  I think that this is the best one I have arrived at so far. I am happy to present some of the alternatives if we have time.

This is a relatively easy concept, however the number of steps needed to perform this manually with Blender would be extremely time consuming.  This is where the power of the Python API really shines.
It empowers users to accomplish their ideas with less effort.

## Start with your waxup file

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case8/waxup.png)

## Assign Teeth to a Bridge and Join Together
* Select all of your crown units in the 3DView by **'Shift + RightClick'**
* Press **"Plan Selected Units as Bridge."**  You can make all 6 units as a single temporary, or you can select the right side as one bridge and the left side as another bridge

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case8/solid_bridge.gif)

## Generate Bridge Shell
* Use the function **"Make Bridge Shell"** to apply boolean modifiers to join all of the teeth.  Ensure that the teeth overlap enough at the contacts to join.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case8/boolean_cast.gif)

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case8/boolean_cast2.gif)

* Use the function **"Prep from Shell"** from the Crown functions

* **'Join Intaglios to Shell'** to make the bridge solid


## Subtract the Altered master Cast
*  For this, you can manually add a boolean modifier with difference to the master model.