# Denture Setup
ODC has some tools to help plan large sets of teeth quickly.  These tools are being improved right now.  The tools demonstrated in this case are the older versions and hopefully will soon be replaced with improved occlusion and adaptation to the curve.

## Import the Models
These models are already mounted.  Ignore the small bumps on the surface.  The are resin blobs placed on the casts to help scan the edentulous model.  Or you can open **"Case_7_1.blend"**

## Use Grease Pencil to Draw Reference Lines

*  Set the grease pencil target to Cursor, and place the 3D cursor on the surface of the maxillary cast
*  Mark the incisive papilla with a horizontal line stroke
*  Enable Editing on the Grease Pencil Strokes
*  Select the stroke and duplicate it **'Shift + D'** then **'RightMouse'** to cancel the grab
*  **'G'** then **'Y'** then **'7'** to move the line 7mm anterior to estimate the incisal edge position
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/grease_p1.gif)
*  Set the cursor on the ridge
*  Draw a line estimating the center of the posterior ridge
*  Select the stroke
*  **'Shift + D'** to duplciate the stroke, and **'Right Click'** to cancel the 'grab'
*  **'G'** then **'X'** then **'-4'** to move the line 4mm to the vestibule to mark the buccal cusp tips
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/grease_p2.gif)

## Use 'Arch Plan Curve' to draw an initial Bezier Curve
This tool is a convenience tool to help place Bezier Curves in your project.  The help box is a little cluttered but on you full screen it should look better

* Open the Bridge tab in ODC or  you can call the function from the spacebar menu.
* Click around the arch to place curve points on the ridge
* Don't place too many
* Press **'Enter'** When done
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/arch_curve2.gif)

*  Select the curve and press **'Tab'** to go into Edit Mode
*  Translate the curve points to the guide lines from the occlusal view
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/develop_arch1.gif)

*  Switch to the frontal view **'NumPad 1'**
*  Select all the curve points by press **'A'** or by selecting them one by one
*  **'S'** then **'Z'** then **'0'** which will flatten them in the Z direction (a neat trick)
*  **'G'** to then move the occlusal plane down to the other guide line
*  Adjust as necessary
*  **'Case_7_1.blend'** has up the this step completed.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/develop_arch2.gif)

## Use the Arch Planning Functions
*  Typically, using 'Max' + 'Fossa' followed by 'Mand' + 'Buccal'  gives an aproximation of normal occlusion
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/arch_class_I.gif)
* Using 'Man' + 'Fossa' and 'Max' + 'Buccal' will give bilateral and anterior cross bite
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/Case%207/arch_class_III.gif)
*  Using 'Buccal' for both, will give edge to edge
