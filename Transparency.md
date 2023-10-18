Transparency in threejs is hard. The easy part is setting transparency on the object's material, then you can freely change the opacity. But there are some "gotchas" along with this.

Mainly the problem is the rendering order. Threejs is apparently not smart enough to sort our models. The result is that sometimes making an object transparent will only turn it black, but not actually become fully transparent. This happens when the transparent object is rendered before the object in the back (behind the transparent object). I don't know the internal reasons why this is the case, but to combat it, the table below lists the rendering order set on our models.

For more details on transparency gotchas, see the threejs manual [on transparency](https://threejs.org/manual/?q=trans#en/transparency)

Leave large gaps between render orders so that new models may be inserted between others.


# Render Order Table
For reference, this table holds the render order for all models and should be updated as new models are added.

| Model      | Render Order |
|------------|--------------|
| Hemisphere | 0            |
| Plane      | 0            |
| PFSS Lines | 10000        |