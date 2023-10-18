The major feature of the application is rendering the images on 3D models. We use [threejs](https://threejs.org/) as the main graphics engine. Some models used for rendering have been created specifically for use with this application.

# Model Workflow
![Sequence diagram of model creation](http://www.plantuml.com/plantuml/png/RP112i8m44NtESNGbIwyG1TIgGW5NKaFC2GVBAH9oOoB8jxTDbaenMN--ppofn7bfC_HcxwZmv7k5W4rdPoZAyz89WShgMxHmTE5hSOqLpMr2Qp8wUurPZX2sR7oUs_Qw3si3Z48vOwOZM6L5hAu7Z4AYASfnIaDhA1Yj9v5JAdz_KLvjxcsWJzx2kY2A0UBxwY-gyjEEaDvy68Q1BUSumC0)

- The user begins the flow when they select "Add Layer" in the UI.
- The details in the requested layer are passed to the scene, which asks the model factory to create the model for this layer.
- The model factory determines which model class to use based on the given metadata, and returns a model instance to the scene.
- The scene stores the model information and renders it, and also passes the new model metadata back to the UI.

# Model Interface
The Model interface is defined in [`types.ts`](https://github.com/Helioviewer-Project/helios/blob/main/src/common/types.ts).

This interface provides the functions needed on the model instance to pass information from the scene into the model and ultimately into the threejs renderer.

## SDO Model
![Sequence of creating SDO model](http://www.plantuml.com/plantuml/png/RP71pe8m48JlVOeDrp__2t0m68q91wCHNc1J9eY11TjoyEsjhGafU6hsczdff2siO-FceLUJFplTJIoEwhi17ZPXbOOW8TbvRD3JYRKRpIjBjUfueQ2dV7yjLKYY_zqw8AU30Ji4gbPYy2-XETNT038iBUYFD3SG3RKumeA_BQSRdZEietBW5bPvjicAqcfxMo_EfLZ7el6xeOPWQuqyMBvl--ab3Knqgi8F_XVU)

As an example, the source code for creating models for SDO and other full-disk images can be found in [`model_factory.js:CreateSolarModel`](https://github.com/Helioviewer-Project/helios/blob/main/src/Scene/model_factory.js) (aside: if you would like a task, try migrating the code that creates the model into its own file within the `src/Models` folder).

When a model is created, the following metadata is provided:
| metadata | description |
|----------|-------------|
| Source ID | The unique ID for an observatory or other data source, these align with Helioviewer's Data Source API |
| Start Date | The start of the time range being rendered in the scene |
| End Date | The end of the time range being rendered in the scene |
| Cadence | The amount of time between each time step from start to end (in seconds) |
| scale | Scale of the image (vague because this author isn't sure what unit this is at the time of writing...) |

Using this metadata, the SDO Model code will query the Helioviewer API for images between the given start and end dates at each time step in between. These images are downloaded and turned into textures within the device's GPU (via threejs). The metadata for each texture and date is stored in the model instance, and a single model is rendered to the scene.

### SDO Model Animation
![Sequence diagram for animation](http://www.plantuml.com/plantuml/png/LSuv3W8n38NXtgTm2GKNc09DGGlD30U8aYSmoX8bZk3uM2p5L2x-pzARkxgc8qMgTiLBTLbvySWWNsA4Locvyxa4nBv1wxq1ZquVp8VZpqoyG5T9s5tmv9DJxEbRpFoV9hxMO8abkHjOyTBHG3GZ1nlp1W00)

When the user presses the play button to begin an animation, the scene executes `SetTime()` via the Model interface. This notifies the SDO model that it should update its texture to align with the new Date. By doing so, the animation appears as the textures continuously update.

## PFSS Model
The PFSS model in Helios is backed by PFSS field lines traced with [pfsspy](https://pfsspy.readthedocs.io/en/stable/index.html).

The field lines are generated with [`LinePlotterGong.py`](https://github.com/Helioviewer-Project/helios/blob/main/server/scripts/pfss/LinePlotterGong.py). This is a long running script which uses [FIDO](https://docs.sunpy.org/en/stable/generated/api/sunpy.net.Fido.html) to download GONG data, which is fed into pfsspy to trace the field lines.

Once traced, these lines are stored in a binary format which can be read with [`server/scripts/pfss/pfss.py`](https://github.com/Helioviewer-Project/helios/blob/main/server/scripts/pfss/pfss.py). The binary files contain lists of points that make up each line.

In the web client, the lines are parsed with [`pfss.ts`](https://github.com/Helioviewer-Project/helios/blob/main/src/common/pfss.ts) and rendered with [`Models/MagneticField/FieldLoaderGong.ts`](https://github.com/Helioviewer-Project/helios/blob/main/src/Models/MagneticField/FieldLoaderGong.ts) and [`Models/MagneticField/MagneticField.js`](https://github.com/Helioviewer-Project/helios/blob/main/src/Models/MagneticField/MagneticField.js).
- `FieldLoaderGong.ts` is the loader called by the Model Factory. It downloads the pfss binaries generated with `LinePlotterGong.py`, then passes them to `MagneticField.js`. `FieldLoaderGong.ts` also implements a class called `LineManager` which implements the Model Interface and handles swapping out the set of lines based on the given time.
- `MagneticField.js` performs the line drawing via threejs based on the given line data.

# How to create a new Model
If you'd like to create a new model, you must do the following:
1. Write the source code which gathers data for your model and renders it in threejs in the `Models` folder. This part is model specific, though some models can use the same renderer i.e. full-disk images are already supported with the existing SDO model. Make sure your model conforms to the Model interface.

2. Add a new source ID to [`sources.ts`](https://github.com/Helioviewer-Project/helios/blob/64b203ed4ba5a5b68d52ea9c069e7bcfb530fd42/src/common/sources.ts). This will immediately add your new model to the data source dropdown in the UI.

3. Update the `CreateModel` function in the model factory to load your new model upon request. Add the line:
```javascript
if (source === GetModelFromName("My new model")) {
    return await MyModelLoader();
}
```
Replace "My new model" with whatever you named it in step 2. And "MyModelLoader" with your model loader created in step 1.

The first step is of course the most difficult part. The [threejs library](https://threejs.org) provides decent documentation information on how to render 3D objects within the framework.