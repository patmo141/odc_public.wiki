## Base Mesh
## Normals
## Vertex Groups
## Multires
## Sculpting
## Snapping to Scans
## Mirroring To Save Time

##Convenience Scrips
### Renaming
  Sometimes while working on a library, artists/users will rename teeth to help them keep track of different version or adjustemnts they have made.  When it's time to make the final library, all the teeth should have a name representing their tooth number in the International System.

'import bpy
C = bpy.context
for ob in C.selected_objects:
    if len(ob.name) > 2:
        ob.name = ob.name[0:2]'

### Applying Constraints

`import bpy`
`C = bpy.context`

`for ob in C.selected_objects:`
    `if len(ob.constraints):`
        `mx = ob.matrix_world.copy()`
        `for c in ob.constraints:`
            `ob.constraints.remove(ob.constraints[c.name])`
                
        `ob.matrix_world = mx`
        `ob.update_tag()`