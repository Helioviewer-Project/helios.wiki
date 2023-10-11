Welcome!

This guide intends to give an overview of Helios's software architecture. These are the components that make up the application and how each component works together with the others.

Starting at the highest level, consider the following components.

![Component Breakdown](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuOeEzOpbYWvEJirB1T91gNafgKMfHK2cRtvAQaunaE4Ou0cam0frxI0gOQAw204e3HI0QOGoG488Ons0BA2r0000)

1. The UI, user interface, gets input from the user about what ought to be rendered.
2. Once the user requests data, that information is passed to the Scene, where it queries external APIs to get the necessary data.
3. The Scene then builds model objects, these models represent how the data will be rendered.
4. Ultimately these models get added to the renderer, and are displayed and interacted with.

Within each component are subcomponents.

1. [[User Interface]]
2. [[Scene]]
3. [[Model Objects]]
4. [[API]]
5. [[Renderer]]