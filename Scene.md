The scene makes up the core of the rendering portion of the application. This contains metadata about what is being rendered, and it works with the underlying threejs library to control what is actually rendered in the scene.

## Scene.js
The entry point for the scene is [scene.js](../blob/main/Scene/scene.js). The scene is controlled with mainly 3 functions:
1. [`AddToScene()`](../blob/main/Scene/scene.js#L50) - Adds content to the scene
2. [`RemoveFromScene()`](../blob/main/Scene/scene.js#L83) - Removes content from the scene
3. [`SetTime()`](../blob/main/Scene/scene.js#L104) - Specifies the current time of the scene

There's a lot of behind the scenes work that goes into building the scene. `AddToScene()` takes a set of parameters that are passed along to [[Images]] which will return image data. The Image data is forwarded to the [[Model Factory]] which converts images into textures, and applies those textures to a [[Model]]. The model then contains both an actual 3D model, a list of textures, the dates for those textures, and the observer's position for those textures. The observer position is the point in space where the image was taken from, this is used to orient the model to make sure the image being displayed is pointing towards the observatory that created the image.

Since the models each have a list of textures with timestamps, when the Scene time is updated, the Scene will notify all the models to select their texture that is nearest to the scene time. In this way, all models in the scene will update their images and re-orient themselves in the scene. Animation is achieved by simply updating the scene time at a regular interval like 24fps. The time is set with the `SetTime()` function.

`RemoveFromScene()` is used to remove specific models from the scene that are no longer required.

## Callbacks
The scene contains some callbacks which are used to notify the UI elements of changes to the scene. When the scene time is updated either by animation or by manually changing it, the scene has allows the UI to register listeners to be notified of changes. This is the way that the scene time on the front end stays up to date with the actual scene time stored in this module.

