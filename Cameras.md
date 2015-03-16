*This is the technical documentation for Tangram's cameras. For a conceptual overview of the camera system, see [[Overview: Cameras]].*

###`Cameras`

The `cameras` element is a required top-level element in the [[scene file]].
Cameras have only one sub-element: the *camera name*.
```yaml
cameras:
    camera1:
        type: perspective
    camera2:
        type: perspective
    overview:
        type: isometric
```

### Camera names
Required _string_. Can be anything except the [[reserved keywords]]. No default.

```yaml
cameras:
    myCamera:
        type: perspective
    camera2:
        type: perspective
    lock-off:
        type: perspective
```
## shared camera parameters

###`type`
Required _string_. One of `perspective`, `isometric`, or `flat`. No default.
```yaml
cameras:
    camera1:
        type: perspective
    camera2:
        type: isometric
    overview:
        type: flat
```

###`position`
Optional parameter. `Obj` or `[number, number]`. Defaults to `[-74.00976419448854,40.70532700869127]`, the southern tip of Manhattan.

Sets the longitude and latitude of the camera, in degrees.
```yaml
position: { lng: -73.97297501564027, lat: 40.76434821445407 }
position: [-73.97297501564027, 40.76434821445407]
```

###`zoom`
Optional _int_. Default: `15`

Sets the zoom level of the view, in standard Web Mercator zoom levels.

###`active`
Optional _boolean_. `true` or `false`. Default: `true`.

Sets the camera which provides the active view in the map. Defaults to `true`. If multiple cameras are active, the first one defined in the scene file will take precedence.

##`perspective` camera parameters

###`focal length`
Optional _number_ or _[[stops]]_. Defaults to `1`. Unitless.

Sets the amount of vertical exaggeration in the z-plane. Changes the apparent height of extruded elements. Higher values = more exaggeration.

###`vanishing point`
Optional _[number, number]_. Defaults to `[0, 0]`. Optional units: `px` or `m`. Defaults to `px`.

Sets the apparent perspective origin, in pixels from the center of the screen.

###`fov`
Optional _number_. Defaults to `90`

Sets the "field of view" of the camera, in degrees.

##`isometric` camera parameters

###`axis`
Optional _[number, number]_. Default: `[0,1]`

Sets the axis and amount of the isometric camera's perspective, which controls which direction and scale of extruded objects' apparent height. In [x, y]. A value of `1` roughly equals a scale of 100%. Larger values produce more scaling.

```yaml
isometric-cam:
        type: isometric
        axis: [1, .5]
```
###`zoom`
Optional _int_. Default: `15`

Sets the zoom level of the view, in standard Web Mercator zoom levels.

##`flat` camera parameters

The `flat` camera has no unique parameters.