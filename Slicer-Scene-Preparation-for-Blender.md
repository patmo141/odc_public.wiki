##  Introduction
There are a few small steps when setting up your 3D Slicer scenes that will help your work in Blender be more efficient.*
* Centering the DICOM data
* Cropping the DICOM data
* Exporting a bone/hart tissue segmentation

By doing these 3 steps in 3DSlicer first, it will simplify the overall workflow.

## Loading DICOM Data
Import your dicom data as usual.
[[images/prepare slicer for blender/load_dicom_data.png]]
## Center Volume
Centering the volume will make the alignment in Blender more convenient.  For many CT Scanners, it can also make it more convenient in Slicer.
1. Go to the Volume Render module, and make the volume visible in the 3D View by pressing the "eye" icon.
[[images/prepare slicer for blender/volume_visible_3D.png]]
2. Then go to the Volumes module, expand the Volume Information tab and press "Center Volume"
[[images/prepare slicer for blender/center_volume_3D.png]]
3. Press the Show ROI icon, and also Press the small icon in the upper left of each slice view to recenter the slices.
[[images/prepare slicer for blender/center_slices_show_ROI.png]]
## Crop Volume
Drag the handles of the white box in any of the slice views or the 3D view until the desired region is selected.  You can choose to replace the existing volume data or duplicate the cropped region into a new volume.
[[images/prepare slicer for blender/crop_volume.png]]

## Use Segmentation Editor
Go to the Segmentation Editor, and create a new segmentation.  Use the threshold effect to select the teeth and bone.  When the label map appears to approximate the desired structure, press apply.  Then press the "Show 3D" icon. You may need to to turn off the 3D View Volume Rendering or change the volume preset to be able to see the surface.
[[images/prepare slicer for blender/segment_editor.png]]
[[images/prepare slicer for blender/show_segmentation_3d.png]]
If satisfied, convert the segmentation to a model
[[images/prepare slicer for blender/convert_segment_to_model.png]]
Then export the model as STL file.
[[images/prepare slicer for blender/save_model_stl_file.png]]