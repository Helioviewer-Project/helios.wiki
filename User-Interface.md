The user interface is what the user sees on the web page.
Helios doesn't use any 3rd party rendering libraries like angular, react, vue, etc. It uses vanilla JavaScript in a very elegant way.

All UI code is written in the HTML page. The associated JavaScript files are used to extract values from input fields or respond to user interaction.

The only exception to this are the Animation Controls, since that script contains logic for managing the animation, as you will see below.

The UI can be broken down in the following sections, each section has its own javascript file associated with it.
![HeliosUI2](https://user-images.githubusercontent.com/94071409/191815786-f2964f60-ea9a-4ae1-82c7-079e7caadca5.png)

## Date Range Picker
The Date Range Picker is used to specify the date range to use when querying solar data.
Start and End dates are self explanatory. Images will be loaded between these times.
Cadence specifies the number of seconds between each image to be loaded. For example If you set cadence to be 3600 seconds (1 hour), then images will be requests for the Start time, Start time + 1 hour, Start time + 2 hours, etc, Start time + N hours. Where the last date queried is less than the End date.

For Development purposes, this UI element has a function with returns these values. See [`GetDateRange()`](../blob/main/UI/date_range_picker.js#L31)

## Data Source Picker
The Data Source picker is the UI element for selecting which observatory should be used when data is requested.

For development purposes, this UI element has a function which returns the value of the dropdown. See [`GetDatasource()`](../blob/main/UI/datasource_picker.js#L21)

## Resolution Picker
The resolution picker specifies how large the images should be. Lower resolution will appear more blurry when you zoom in than higher resolution images. But Higher resolution images take more processing power to render smoothly. So the user can modify this as needed.

For development purposes, this UI element has a function which returns the width and height of the square image. See [`GetResolution()`](../blob/main/UI/resolution_picker.js#L21)

## Source Controls
The full source controls implementation isn't done at the time of writing. It is meant to be the UI element which allows the user to control what is being rendered in the scene. Currently it is only this add button. When clicked, it queries the Date Range Picker, Data source picker, and Resolution picker and adds that content to the scene.

See [`AddSource()`](../blob/main/UI/source_controls.js#L42)

## Animation Controls
The animation controls manage animating the scene. It currently uses the Date Range Picker to determine the start/end times of the animation, though this may change in the future. It works by taking setting the scene time to the currently selected start time, this notifies the scene to render the solar data that matches that timestamp. Then to get the next frame it takes Start Time + Cadence. Then it tells the scene to render that time. It does this at the speed specified by the FPS input field.

Put simply the algorithm begins when the play button is pressed
1. Determine the number of seconds required to achieve the specified FPS
2. Set the current scene time to start time
3. Use setInterval to periodically call a function that updates the scene time.
4. Each interval, set the scene time to current time + cadence.

The scene itself knows how to choose the correct data to display. See [`Play()`](../blob/main/UI/animation_controls.js#L86)

## Scene Time
The Scene time UI element controls the current scene time. The animation controls override this when the animation is played. When it's not playing, then the scene time can be changed manually using this input field. The input field is used to control the current scene time, and the large date in the center of the screen is the actual rendered scene time.

See [the field input listener](../blob/main/UI/scene_time.js#L26)

## Scene
The scene is the 3D scene being rendered, it's out of scope of the UI elements, See [[Scene]] for details.