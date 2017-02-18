# Temporary Shell
There are several ways I have played with this process in the past.  I think that this is the best one I have arrived at so far. I am happy to present some of the alternatives if we have time.

This is a relatively easy concept, however the number of steps needed to perform this manually with Blender would be extremely time consuming.  This is where the power of the Python API really shines.
It empowers users to accomplish their ideas with less effort.

## Start with your waxup file

![](IMAGE OF WAXUP)

## Let ODC Know which teeth belong to the bridge
* Select all of your crown units in the 3DView
* Press **"Plan Selected Units as Bridge."**  You can make all 6 units as a single temporary, or you can select the right side as one bridge and the left side as another bridge

## Generate Solid Outer and Inner Parts of the Bridge
* Use the function **"Prep from Shell"** from the Crown functions
* Use the function **"Make Bridge Shell"** to apply boolean modifiers to join all of the teeth with boolean modifiers
* **'Join Intaglios to Shell'** to make the bridge solid

## Subtract the Altered master Cast
*  For this, you can manually add a boolean modifier with difference to the master model.