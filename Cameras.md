*This is the technical documentation for Tangram's cameras. For a conceptual overview of the camera system, see [[Overview: Cameras]].*

####Contents:  
[cameras](#cameras): [camera names](#camera-names)  
[common camera parameters](#common-camera-parameters): [type](#name), [position](#position), [zoom](#zoom), [active](#active)  
[perspective camera parameters](#perspective-camera-parameters): [focal_length](#focal_length), [vanishing_point](#vanishing_point), [fov](#fov)  
[isometric camera parameters](#isometric-camera-parameters): [axis](#axis)  
[flat camera parameters](#flat-camera-parameters)

####`Cameras`

The `cameras` element is a required top-level element in the [[scene file]]. Individual cameras are defined by a *camera name* under this element.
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
## common camera parameters

####`type`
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

####`position`
Optional parameter. `Obj` or `[number, number]`. Defaults to `[-74.00976419448854,40.70532700869127]`, the southern tip of Manhattan.

Sets the longitude and latitude of the camera, in degrees.
```yaml
position: { lng: -73.97297501564027, lat: 40.76434821445407 }
position: [-73.97297501564027, 40.76434821445407]
```

####`zoom`
Optional _int_. Default: `15`

Sets the zoom level of the view, in standard Web Mercator zoom levels.

####`active`
Optional _boolean_. `true` or `false`. Default: `true`.

Sets the camera which provides the active view in the map. If multiple cameras are active, the camera defined first in the scene file will take precedence.

##perspective camera parameters

####`focal_length`
Optional _number_ or _[[stops]]_. Unitless. Defaults to `[[16, 2], [17, 2.5], [18, 3], [19, 4], [20, 6]]`.

Sets the amount of vertical exaggeration in the z-plane. Changes the apparent height of extruded elements. Lower values = more exaggeration.

####`vanishing_point`
Optional _[number, number]_, in `px`. Defaults to `[0px, 0px]`. Units default to `px`.

Sets the apparent perspective origin, in pixels from the center of the screen.

####`fov`
Optional _number_. Defaults to `90`

Sets the "field of view" of the camera, in degrees.

##isometric camera parameters

####`axis`
Optional _[number, number]_. Default: `[0,1]`

Sets the axis and amount of the isometric camera's perspective, which controls which direction and scale of extruded objects' apparent height. In [x, y]. A value of `1` roughly equals a scale of 100%. Larger values produce more scaling.

```yaml
isometric-cam:
        type: isometric
        axis: [1, .5]
```

##flat camera parameters

The `flat` camera has no unique parameters.