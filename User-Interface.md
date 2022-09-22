The user interface is what the user sees on the web page.
Helios doesn't use any 3rd party rendering libraries like angular, react, vue, etc. It uses vanilla JavaScript in a very elegant way.

The UI can be broken down in the following sections, each section has its own javascript file associated with it.
![HeliosUI2](https://user-images.githubusercontent.com/94071409/191815786-f2964f60-ea9a-4ae1-82c7-079e7caadca5.png)

## Date Range Picker
The Date Range Picker is used to specify the date range to use when querying solar data.
Start and End dates are self explanatory. Images will be loaded between these times.
Cadence specifies the number of seconds between each image to be loaded. For example If you set cadence to be 3600 seconds (1 hour), then images will be requests for the Start time, Start time + 1 hour, Start time + 2 hours, etc, Start time + N hours. Where the last date queried is less than the End date.

For Development purposes, this UI element has a function with returns these values. See [I'm a relative reference to a repository file](../../blob/main/UI/date_range_picker.js#L31)