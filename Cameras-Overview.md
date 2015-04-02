*This is a conceptual overview of Tangram's cameras. For a complete technical reference of camera configuration and parameters, see [[cameras]].*

To control the view of the data being mapped, Tangram uses cameras similar to those found in other 3D applications and libraries, with a few twists to accommodate web map conventions.

Most 2D web maps control their view area with a "zoom level", which sets the viewable area of a map and determines which map tiles to load. However, in most 3D contexts (including real life), what you see through a camera is dependent on its position, focal length, and field of view, and there isn't a strict analogue to zoom level.

To support zoom levels in a 3D context, our perspective camera allows position, field of view, and zoom level to be interdependent – each parameter can affect the others in ways that 3D cameras don't normally allow.

Apart from this, our cameras should be recognizable to anyone familiar with 3D. (You can't currently rotate or tilt our cameras.)

## Camera types

Tangram has three camera types: `perspective`, `isometric`, and `flat`.

### perspective camera

In most ways the **perspective** camera functions like a typical 3D camera – it has a position, a field of view, and a focal length. Unlike normal 3D cameras, you can't tilt or rotate it. It also has a number of unique parameters, including `zoom_level` and `vanishing_point`.


[ ![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/perspective.png) ](http://tangrams.github.io/tangram-docs-assets/?cameras/perspective.yaml)

```yaml
cameras:
    camera1:
        type: perspective
```

#### `zoom_level`
The `zoom_level` parameter effectively allows the other parameters of the perspective camera to peg themselves to a particular field of view, and to modify themselves to maintain it. For instance, if you change the camera's focal length, the camera will modify its position automatically to maintain a consistent view area, and therefore a consistent zoom level. (You might know this trick as a "dolly zoom", first used in Hitchcock's Vertigo, and frequently used by Kubrick.)

Here's a diagram of a typical perspective view:  
![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/perspective.jpg)
![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/perspective-view.jpg)

Here, the focal length is decreased, and the camera moves toward the model, to keep the field of view consistent:  
![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/zoom.jpg)
![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/zoom-view.jpg)


```yaml
cameras:
    camera1:
        type: perspective
        zoom-level: 15
```

Note that this functionality is always on in Tangram, even if you don't specify a `zoom_level` in the scene file. This is because we are using standard map interface conventions, which include a "zoom level" by default.

#### `vanishing_point`
The perspective camera also allows the apparent origin of perspective (aka the vanishing point) to be changed – this produces an effect you would normally only get by pointing the camera somewhere else and then cropping the resulting image.

[ ![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/origin.png) ](http://tangrams.github.io/tangram-docs-assets/?cameras/origin.yaml)

```yaml
cameras:
    camera1:
        type: perspective
        vanishing_point: [1000,-1000]
```
### isometric camera

More properly called an orthographic or parallel projection, the **isometric** camera can be thought of as a perspective camera with an infinitely long focal length. It produces a flattened perspective that can resemble satellite photos, or the view through a telephoto lens.

![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/isometric.jpg)
![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/isometric-view.jpg)

[ ![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/isometric.png) ](http://tangrams.github.io/tangram-docs-assets/?cameras/isometric.yaml)

```yaml
cameras:
    camera1:
        type: isometric
```
#### axis

The isometric camera allows modification to the orthographic axis, to produce effects which would normally require moving and rotating the camera.

[ ![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/axis.png) ](http://tangrams.github.io/tangram-docs-assets/?cameras/axis.yaml)

```yaml
cameras:
    camera1:
        type: isometric
        axis: [1, 1]
```

## flat camera

The **flat** camera is a shortcut to a view which can be produced by the other two cameras, but is simpler to setup and use. It has no 3D perspective at all, and shows a perfectly flat top-down view of your map.

[ ![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/cameras/flat.png) ](http://tangrams.github.io/tangram-docs-assets/?cameras/flat.yaml)

```yaml
cameras:
    camera1:
        type: flat
```
