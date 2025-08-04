**Note:** ArtMeshes are parts of your model. They're basically the layers in the base PSD for your model. Some settings can be customized per ArtMesh for your model.

## Setting up layer groups

Instead of setting up functionality like color overlays manually for each ArtMesh/layer, you can alternatively first create a [layer group](https://github.com/DenchiSoft/VTubeStudio/wiki/ArtMesh-Groups) and then use that group to batch-apply the color to all ArtMeshes contained in the group.

## Customizing ArtMesh functionality for your Model

You can add functionality to individual ArtMeshes in your model by first loading the model and then accessing the following menu.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/add_functionality_artmeshes_1.png|alt="Adding functionality to ArtMeshes"]]

The following functionality can be customized/added per ArtMesh for Live2D models:

* [Create layer/ArtMesh groups](https://github.com/DenchiSoft/VTubeStudio/wiki/ArtMesh-Groups)
* Exclude items from pinning to the ArtMesh.
* Select ArtMeshes that delete items from the scene when you drop them on there.
* Customize how the [Display Light Overlay System](https://github.com/DenchiSoft/VTubeStudio/wiki/Display-Light-Overlay) affects the ArtMesh.
* Customize [multiply/screen color overlay](https://github.com/DenchiSoft/VTubeStudio/wiki/Recoloring-Models-and-Items) for ArtMeshes.

From this menu, you can also turn off smoothing for selected Live2D parameters when sending them via VNet, which can be useful for parameters that repeat or should only have specific discrete values.

This will be described in a bit more detail in the following sections.

### Exclude items from pinning to the ArtMesh

You can pin items (PNGs, GIFs, etc.) to your Live2D model, see "[[Item System]]". Sometimes, you may want to exclude parts of your model from this and make sure items can't pin to them. Usually that's ArtMeshes like blushes, semi-transparent or invisible overlays and so on. You can do so by turning them off in the list.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/add_functionality_artmeshes_2.png|alt="Exclude ArtMeshes from item pinning"]]

### Select ArtMeshes that delete items from the scene when you drop them on there

You can select ArtMeshes that delete any items that are dropped on them. You could for example use that for your mouth-related ArtMeshes to make your model "eat" items.

### Customize how the Display Light Overlay System affects the ArtMesh

With the [Display Light Overlay System](https://github.com/DenchiSoft/VTubeStudio/wiki/Display-Light-Overlay), you can overlay your model with the color from a game, video, etc.

You can customize how much this system affects parts of the model. Using this customization, you could for example make parts of your model (like the eyes) stand out more by making them "glow in the dark".

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/add_functionality_artmeshes_3.png|alt="Customize Lighting Overlay System"]]

### Customize multiply/screen color overlay for ArtMeshes

You can set a static multiply/screen color overlay for each ArtMesh and completely re-color your model that way, for example to change the hair or eye color.

Please only ever do this after getting permission to do so from your artist. For more info on how to use this and also how to load recoloring presets using hotkeys, see [this page](https://github.com/DenchiSoft/VTubeStudio/wiki/Recoloring-Models-and-Items).
