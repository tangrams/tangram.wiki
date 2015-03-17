*This is the technical documentation for Tangram’s cameras. For a conceptual overview of the camera system, see [[Overview: Lights]].*

# `Lights`

Individual lights are define by a *light name* under the top-level element ```lights:``` in the [[scene file]]. 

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

## Light *NAME*

Required _string_. Can be anything except the [[reserved keywords]]. No default.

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

## Light `type`

Required _string_. One of `ambient`, `directional`, `point` or `spotlight`. No default.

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

## *Common* light properties

### `ambient`

Optional parameter. `[brighnes_number]`, `[ red_number, green_number, blue_number], [`hex-color`] or [`css color name`]. Numerical values goes from `0` to `1`. Default to the `diffuse` value.

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
				ambient: .3
        diffuse: white
```

### `diffuse`

Optional parameter. `[brighnes_number]`, `[ red_number, green_number, blue_number], [`hex-color`] or [`css color name`]. Numerical values goes from `0` to `1`. Default to the geometry `color`.

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
				ambient: .3
        diffuse: white
```

### `specular`

Optional parameter. `[brighnes_number]`, `[ red_number, green_number, blue_number], [`hex-color`] or [`css color name`]. Numerical values goes from `0` to `1`. Default to `null`.

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
				ambient: .3
        diffuse: white
				specular: ‘#FFFF99’
```

### `shininess`
Optional parameter. `[exponent_number]`. Default to `0.2`.

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
				ambient: .3
        diffuse: white
				specular: ‘#FFFF99’
				shininess: 2.0
```

## *Directional* light properties

### `direction`

Required vector. `[x, y, z]`. Defaults to `[0.2, 0.7, -0.5]`

```yaml
lights:
    light1:
        type: directional
        direction: [0, 1, -.5]
        diffuse: white
        ambient: .3
```

## *Point* light properties

### `position`

Required vector. Meters: `[x, y, z]`, Pixels `[ px, px, px]` or `[lat,lon]`.

```yaml
lights:
    light1:
        type: point
        position: [0px, 0px, -700px]
				origin: camera
        diffuse: white
        ambient: .3
```

### `origin`

Optative _string_. `world`, `camera` or `ground`. defaults to `world`.

```yaml
lights:
    light1:
        type: point
        position: [0px, 0px, 300px]
				origin: ground
        diffuse: white
        ambient: .3
```

### `radius`

Optative number or range of number. `number` or `[ inner_number, outer_number]`. Default to `null`

```yaml
lights:
    light1:
        type: point
        position: [0px, 0px, -700px]
				origin: camera
        diffuse: white
        ambient: .3
				radius: [300,700]
```

### `attenuation`

Optative number. `number`. Default to `1`

```yaml
lights:
    light1:
        type: point
        position: [0px, 0px, -700px]
				origin: camera
        diffuse: white
        ambient: .3
				radius: [300,700]
				attenuation: 0.2
```

## *Spotlight* properties

### `direction`

Required vector. `[x, y, z]`. Defaults to `[0.2, 0.7, -0.5]`

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
```

### `position`

Required vector. Meters: `[x, y, z]`, Pixels `[ px, px, px]` or `[lat,lon]`.

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
```

### `origin`

Optative _string_. `world`, `camera` or `ground`. defaults to `world`.

```yaml
lights:
    light1:
        type: spotlight
        direction: [0, 1, -.5]
				position: [0, 0, 300]
				origin: ground
        diffuse: white
        ambient: .3
```

### `radius`

Optative number or range of number. `number` or `[ inner_number, outer_number]`. Default to `null`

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

Optative number. `number`. Default to `1`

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

Optative number. `number`. Default to `20`.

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

Optative number. `number`. Default to `0.2`.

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