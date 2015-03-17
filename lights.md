*This is the technical documentation for Tangram’s lights. For a conceptual overview of the lighting system, see [[Overview: Lights]].*

#### `Lights`

The `lights` element is a top-level element in the [[scene file]]. Individual lights are defined by a *light name* under this element.

```yaml
lights:
    mainlight:
        type: directional
```

#### Light names
Required _string_. Can be anything except the [[reserved keywords]]. No default.

```yaml
lights:
    light1:
        type: ambient
    directionalLight:
        type: directional
    point-light:
        type: point
```

#### `type`

Required _string_. One of `ambient`, `directional`, `point`, or `spotlight`. No default.

```yaml
lights:
    light1:
        type: ambient
    light2:
        type: directional
    light3:
        type: point
    light4:
        type: spotlight
```

## Common light parameters

#### `diffuse`

Optional parameter. _number_, `[R, G, B]`, `hex-color`, or `css color name`. Numerical values go from `0` to `1`. Defaults to `[1.0, 1.0, 1.0]`.

```yaml
lights:
    light1:
        type: point
        diffuse: white
```

#### `ambient`

Optional parameter. _number_, `[R, G, B]`, `hex-color` or `css color name`. Numerical values go from `0` to `1`. Defaults to the value of `diffuse`.

```yaml
lights:
    light1:
        type: point
        diffuse: white
        ambient: .3
```

#### `specular`

Optional parameter. _number_, `[R, G, B]`, `hex-color` or `css color name`. Numerical values go from `0` to `1`. Default is `null`.

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
        diffuse: white
        specular: ‘#FFFF99’
```

#### `shininess`
Optional _number_. Defaults to `0.2`. Sets the exponent of the specular calculation, which controls the size of the specular highlight; larger values result in smaller highlights. Only takes effect if `specular` is set.

```yaml
lights:
    light1:
        type: point
        diffuse: white
        specular: white
        shininess: 2.0
```

## Directional light properties

#### `direction`

Required _vector_. `[x, y, z]`. Defaults to `[0.2, 0.7, -0.5]`

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
```

## Point light properties

#### `position`

Required _vector_ `[x, y, z]`, _[lat, long]_, or _{ lat: number, lng: number }_. Vectors may be specified in meters `m` or pixels `px`, depending on the value of `origin`. _[lat, long]s_ may be specified as _lists_ or _objects_ of the format _{ lat: number, lng: number}_. No default value. Default unit for vectors are `m`.

```yaml
lights:
    cameralight:
        type: point
        position: [0px, 0px, -700px]
        origin: camera

    worldlight-list:
        type: point
        position: [40.70531887544228,-74.00976419448853, 500m]
        origin: world

    worldlight-object:
        type: point
        position: { lat: 40.70531887544228, lng: -74.009764194488530 }
        origin: world

```

#### `origin`

Optional _string_, one of `world`, `camera`, or `ground`. Defaults to `world`.

Sets the reference point for the `position` parameter:

- `world`: sets x and y in _[lat, lng]_ and z in `m` from the ground
- `camera`: sets x and y in `px` from the camera center, and z in `m` from the camera
- `ground`: sets x and y in `px` from the camera center, and z in `m` from the ground

```yaml
lights:
    light1:
        type: point
        position: [0px, 0px, 300px]
        origin: ground
```

#### `radius`

Optional _number_ or `[inner_radius, outer_radius]`. Assumes units of meters `m`. Defaults to `null`.

If only a single _number_ is set, it defines the outer radius, and the inner radius is set to `0`.

```yaml
lights:
    light1:
        type: point
        diffuse: white
        radius: [300,700]
```

#### `attenuation`

Optional _number_. Defaults to `1`.

Sets the exponent of the attenuation function, which is applied between the inner and outer `radius` values.

```yaml
lights:
    light1:
        type: point
        radius: [300,700]
        attenuation: 0.2
```

## Spotlight properties

#### `direction`

This is the same as the _[directional light](#directional light properties)_'s `position` property.

#### `position`

This is the same as the _point light_'s `position` property.

#### `origin`

This is the same as the _point light_'s `origin` property.

### `radius`

Optional number or range of `number` or `[ inner_number, outer_number]`. Default to `null`

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
				radius: 700
```

### `attenuation`

Optional `number`. Default to `1`

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
				radius: 700
				attenuation: 0.2
```

### `angle`

Optional `number`. Default to `20`.

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
				radius: 700
				attenuation: 0.2
				angle: 45
```

### `exponent`

Optional `number`. Defaults to `0.2`.

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
				radius: 700
				attenuation: 0.2
				angle: 45
				exponent: 10.
```