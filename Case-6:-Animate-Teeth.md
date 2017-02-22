#Animate Teeth
Blender has many powerful animation tools and they can be utilized for planning tooth movements.  The orthodontic tools in ODC are the some fot the newest and least developed.  This is most likely due to the fact that as a general dentist, my orthodontic training and experience is not as strong as the other disciplines.  Never the less, there are some interesting tools to showcase.


##  Pick a Case
You can pick any of the models from the previous cases to work with.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/case_0.png)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/case_1.png)

## Isolate the Teeth [Video](https://youtu.be/OtYBRUn_sJw)
This is by far the most laborious process in digital orthodontics.  There are many research papers dedicated to streamlining and even automating this task. Unfortunately, in Blender, that task is still fairly manual.  I have provided 2 cases with all of the teeth separated.  I would like to you repeat this process for 1 quadrant, then re-open the file I have provided and start there to save time.  It takes about 25-30 minutes to separate all the teeth in an arch.  It is important to save frequently during the segmentation process.  Occasionally bad mesh topology can cause the cut_mesh addon to crash.

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/teeth_separated.png)
* **Case6_0.blend** has this model with all teeth sectioned
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/teeth_separated1.png)
* **Case6_1.blend** has this model with all teeth sectioned
## Re-Set the origins of the teeth
*  Hide the original casts
*  Select your segmented teeth
*  press 'Shift + Ctrl + Alt + C' or choose "Set Origin" from the spacebar search menu
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/set_origin.gif)

## Save your Case!!

## Estimate The Roots [Video](https://youtu.be/RxU7iHWBaVY)
At this point, I do not take any root positions into account in any orthodontic simulations.  However, later I hope to incorporate center of resistance and center of rotation estimates to help more realistically simulate/plan tooth movements.  At this time, the roots just help as a visual aid in planning movements.
*  Run the "Add Roots" function.  Try to estimate the root position by looking down the long axis of the crown.  **'LeftMouse'** on the incisal edge or center of the tooth.
*  After the initial placement, you can adjust root positions with the "Adjust Roots" function.  **'RightMouse'** to select the root tips and use **'G'** and **'R'** to position them just like any other object
*  When finished, press "Finish Roots" in the Orthodontics tool panel.
* **Case6_1_1.blend** has this step completed
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/root_estimates.png)

##  Change How The Roots are Visualized
This can be helpful when planning.  I find I like the conical look when trying to adjust the root relative to the crown, but the thinner lines work better for planning final crown positions.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/root_visualize.gif)

##  Set Root Parents
This function joins the roots to the crown, allowing you to manipulate the crown and the root follow along.  Later is will also set up the modifiers needed to estimate deformation in the gingival tissues
* **"Case6_1_2.blend"** has this step completed
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/root_parents.gif)

## Animate the Teeth 
This step follows the exact procedure as [Warmup 3](https://github.com/patmo141/odc_public/wiki/Warmup-3:--Very-Basic-Animation)
*  Make sure the Frame is at 0 for the beginning of treatment
*  Hit "Capture Position."
*  Move timeline to last frame
*  Rotate and Position teeth to their desired locations
*  Hit "Capture Position"
*  **"Case6_1_3.blend"** has this step completed
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/animate_teeth.gif)

##  Optionally Complete the Case
* **"Case6_1_4.blend** is completed
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/animate_teeth_final.gif)