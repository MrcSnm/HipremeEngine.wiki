# Add Scripting Frontend for loading assets
- HipFS must try to load files from the scripting "assets" folder
- DeferrableLoad must be externalized on interfaces
- Externalize some asset manager functions such as `isLoading`, `loadTexture`, `loadImage`, `loadFont`
- Frontend for loading spritesheets and atlases.


# Add new assets
- Some old implementations are not assets compatible, such as texture atlases, sound effects and animations. Some thought will be done over text only files (such as .json, .ini), but its support on asset manager is not planned.


# Add Examples
- Examples are the best documentation one can get. No examples == no documentation

## Scene Graph:

Building a game without a scene graph is really hard. Implementing it is a real need for medium/big games. That will require:

- Base game object class which can enter on the graph
- TransformableObject
- RenderableObject
- SceneGraph serialization/deserialization

The strategy is still not very clear, but it is a care that will be taken for creating a consistent way to solve problems.


### GUI:

1. Building grounds
- Label
- Button
- RadioButton
- ToggleButton
- TextureButton
- LabelButton
- HorizontalScrollbar
- VerticalScrollbar
- Dialog


2. More involved widgets
- Console
- Message Dialog
- Open/Save File/Folder Dialog
- Folder View

3. Complex Widgets

- TreeView
- DropdownMenu
