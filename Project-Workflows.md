# How To's
## Blender Asset Creation
### Static Mesh
Create the 3D model. RENAME your object to something meaningful. There's nothing worse than an asset folder full of Cube, Cube.001, Cube.002. DELETE all of the objects in the world that are not relevant to the mesh. E.G. DELETE the CAMERA, and DELETE the SUN. The only object in the scene on export should be your asset. MOVE the ORIGIN to the lowest point on the model. This will make object spawning a lot easier because we can spawn the object slightly above the ground if we always know the base of an object. After creating the 3D model, make sure that all of the sub-objects that make up your 3D mesh are physically connected, not just visually connected. Once all of the sub-object meshes are connected as one object, make sure to remove any redundant faces, edges, or vertices because every little bit counts when rendering a large quantity of objects. Make sure to delete faces that are inside the mesh and not visible. Once you have cleaned up your mesh, make and apply the materials. RENAME the materials to something meaningful. These materials will end up in the asset folder, so please rename them. After setting up your materials, your model is now ready to export.
### Animated Mesh
For an animated mesh follow the rules above with the exception that you may have multiple objects that are connected via parent child relationships. You will also have an armature. To set the origin of multiple objects you might have to create an empty object and parent all of the other objects to this. By doing this you can set the origin of the empty parent object and this will be the origin for the entire model.
## Blender To Unity Export Import
### Static Mesh
Static mesh export settings are default except only select the Mesh option for Object Types. If you have a justified reason to have an empty object (see Animated Mesh guidelines) then select the Empty option as well by shift clicking.
### Animated Mesh
Use the following export settings:
<br>
[[/Images/ExportSettings.png|Blender export settings|width = 300px]]
## Unity GameObject Creation
Instructions on where to put new gameobject files
## Unity Prefab Creation
Instructions on where to put prefabs
## Unity Script Creation
Instructions on where to put the scripts