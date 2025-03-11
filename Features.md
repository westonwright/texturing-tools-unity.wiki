# Drawing Surface
The *Drawing Surface* is a script you can place on any object in a scene to enable texture editing on that object. The object **must** have a *Mesh Filter* and a *Mesh Collider*. The drawing surface has multiple features, explained below.

![Drawing Controls](https://user-images.githubusercontent.com/57042424/190006022-970ed731-9713-412d-98c4-c5ebc477f238.PNG)

## Transform/Drawing Mode
While in *Transform Mode*, the object behaves as normal, and cannot be drawn on from the scene view.


While in *Drawing Mode* all transformation tools (translate, scale, rotate) are disabled, as is selecting other objects in the scene. This allows you to draw on the object unobstructed by clicking and dragging across its geometry.
## Channels
Each *Drawing Surface* can have any number of channels that can be swapped between at will. Channels are independent collections of layers with a set resolution and are applied to the correspondingly named texture channel in the object's material. For example, you could have one channel named _MainTex that will apply to the albedo of the object, and another channel named _EmissionMap that will apply to the emission of the object.

For most materials, the primary texture channel is named "_MainTex", so that is the default name of a new channel. 
## Layers
Layers are fairly self-explanatory, although it should be noted that (for now) they are listed in the opposite order you might expect! In the current release, they come in the form of Textures and Layers, although more may be added in the future.

Layers have a standard set of controls. 

![Layer Controls](https://user-images.githubusercontent.com/57042424/190006928-e3828be4-de19-4a27-8aec-b288fb9b6087.png)

1. This checkbox enables or disables the layer temporarily. 

2. This checkbox locks a layer, which prevents it from being drawn on.

3. This arrow moves a layer up or down in the list.

4. This context-sensitive arrow will move a layer in or out of a folder

### Textures
Textures are layers that store pixel data at the resolution defined by its channel. At least one texture layer is required to enable drawing.
### Folders
Folders can store other layers and folders for easy organization. A locked or hidden folder will do the same for all of its children.
## Saving
Your layer data is automatically saved when your unity project is saved.

If you press "Save Drawing As...", you can export your final drawing as a PNG to a desired location.
# UV View
The UV view displays the currently selected Channel and the UV polygon data of the selected drawing surface. It can be drawn on directly, with the added benefit of displaying in RGB when the current channel might not be on the object.

# Drawing Settings
Displays which tool is currently being used and any associated settings. There are currently two tools: Brush, and Eraser