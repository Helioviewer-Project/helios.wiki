The major feature of the application is rendering the images on 3D models. We use [threejs](https://threejs.org/) as the main graphics engine. The models used for rendering have been created specifically for use with this application. If they need to be modified, Blender is my chosen program for dealing with the models.

# Model Workflow
The [[Scene]] begins the flow by asking the Model Factory to return some model objects. It passes along the parameters from the user input fields. The Model Factory uses the [[Images]] module to get well formatted metadata about images. Their URL and spatial position. It uses the Image URL to use threejs's built in texture loader and iterates through the images to build textures.

Some image sources are around the sun, these are rendered on flat planes. Some images are of the full sun disk and these are rendered on the hemisphere sun model. There's a lookup table in `Configuration.js` that specifies which sources should be rendered on planes.

After creating the textures, the images are passed to the [Model Class](https://github.com/Helioviewer-Project/helios/blob/main/Scene/model.js) for rendering. This class handles selecting the correct image to render based on the time in the Scene. As the Scene time changes, it notifies the models and the models choose which image to render and the direction the image should face since it knows the observatory's position. This is also how animation is accomplished, it's simply updating the scene time at specified frame rate.

