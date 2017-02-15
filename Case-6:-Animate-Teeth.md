#Animate Teeth
Blender has many powerful animation tools and they can be utilized for planning tooth movements.  The orthodontic tools in ODC are the some fot the newest and least developed.  This is most likely due to the fact that as a general dentist, my orthodontic training and experience is not as strong as the other disciplines.  Never the less, there are some interesting tools to showcase.


##  Pick a Case
You can pick any of the models from the previous cases to work with.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/case_0.png)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/case_1.png)

## Isolate the Teeth [Video](https://youtu.be/OtYBRUn_sJw)
This is by far the most laborious process in digital orthodontics.  There are many research papers dedicated to streamlining and even automating this task. Unfortunately, in Blender, that task is still fairly manual.  I have provided 2 cases with all of the teeth separated.  I would like to you repeat this process for 1 quadrant, then re-open the file I have provided and start there to save time.  It takes about 25-30 minutes to separate all the teeth in an arch.  It is important to save frequently during the segmentation process.  Occasionally bad mesh topology can cause the cut_mesh addon to crash.

![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/teeth_separated.png)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/teeth_separated1.png)

## Re-Set the origins of the teeth
*  Hide the original casts
*  Select your segmented teeth
*  press 'Shift + Ctrl + Alt + C' or choose "Set Origin" from the spacebar search menu
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/set_origin.gif)

## Save your Case!!

## Estimate The Roots [Video](https://youtu.be/RxU7iHWBaVY)
At this point, I do not take any root positions into account in any orthodontic simulations.  However, later I hope to incorporate center of resistance and center of rotation estimates to help more realistically simulate/plan tooth movements.
*  Run the "Add Roots" function.  Try to estimate the root position by looking down the long axis of the crown.  **'LeftMouse'** on the incisal edge or center of the tooth.
*  After the initial placement, you can adjust root positions with the "Adjust Roots" function
*  Once you have the roots placed, you can keep the root positions
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/tooth_animation/root_estimates.png)
