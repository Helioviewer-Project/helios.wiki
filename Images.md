The images module is used to query and format the data into a usable form for the Scene.
The main entry point for images is the Database module.

# database.js
This module exposes a single function `GetImages` which has receives all the inputs from the user. Note that inputs are passed from the UI module to the Scene module and then to the `GetImages` function. This call stack is part of the design and shouldn't be altered.

These user inputs include the observatory to query, the date range, the spacing (cadence) between images, and the size of the image. `GetImages` will use the [[API]] to query for the image files to use as textures, and the positions in space that those images were taken from.
