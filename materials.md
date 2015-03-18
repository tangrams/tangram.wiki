*This is the technical documentation for Tangram’s materials. For a conceptual overview of the material system, see [[Overview: Materials]].*

# `material`

The `material` element is defined per [[styles]].

```yaml
styles:
    water:
        extends: polygons
        animated: true
        material:
            ambient: .7
            diffuse: [0,0,1]
            specular: white
```

## `material` properties

### `ambient` 
Optional parameter. _color_ ( _number_, `[R, G, B]`, `hex-color`, or `css color name`. Numerical values go from `0` to `1`. Defaults to `[1.0, 1.0, 1.0]`) or _texture parameters_ (see bellow). Defaults to the `diffuse` value. 

```yaml
styles:
    surface:
        extends: polygons
        material:
            ambient: .7
```

### `diffuse`

Optional parameter. _color_ ( _number_, `[R, G, B]`, `hex-color`, or `css color name`. Numerical values go from `0` to `1`. Defaults to `[1.0, 1.0, 1.0]`) or _texture parameters_ (see bellow). Defaults to the geometry `color` value. 

```yaml
styles:
    red-wall:
        extends: polygons
        material:
            diffuse: red 
```

### `specular`

Optional parameter. _color_ ( _number_, `[R, G, B]`, `hex-color`, or `css color name`. Numerical values go from `0` to `1`. Defaults to `[1.0, 1.0, 1.0]`) or _texture parameters_ (see bellow). Defaults to `0`.

```yaml
styles:
    water:
        extends: polygons
        material:
            ambient: .7
            diffuse: [0,0,1]
            specular: white
            shininess: 2.0
```

### `shininess`

Optional _number_. Defaults to `0.2`.

```yaml
styles:
    water:
        extends: polygons
        material:
            ambient: .7
            diffuse: [0,0,1]
            specular: white
            shininess: 2.0
```

### `normal`

Optional _obj_. `normal:{ texture: image_url.jpg, mapping: uv }`. All the texture parameters apply to this property (see bellow) except `spheremap` mode. Default to `null`.

```yaml
styles:
    brick_wall:
        extends: polygons
        material:
            ambient: .7
            diffuse: red
            specular: [0.2,0,0]
            shininess: 0.1
            normal:
                texture: materials/briks.png
                mapping: uv
                scale: 2.0
                amount: 0.8
```

## Texture parameters

`ambient`, `diffuse` and `specular` properties could be define with a texture map instead of a color for that you need to set the `texture` url path and `mapping` mode

### `texture`

Require _string_. `"complete/texture/url.png"`. No default.

```yaml
styles:
    water:
        extends: polygons
        material:
            ambient: .7
            diffuse:
                texture: ./material/sky.jpg
                mapping: spheremap
```

### `mapping`
Require _string_. `uv`, `planar`, `triplanar`, `spheremap`. Defaults to `spheremap`

```yaml
styles:
    wall:
        extends: polygons
        material:
            ambient: .5
            diffuse:
                texture: ./material/rock.jpg
                mapping: uv
                scale: 2.0
            specular: .1
```

### `scale`

Optative _number_ or _2D vector_. `number` or `[x,y]`. Defaults to `[1,1]`

```yaml
styles:
    wall:
        extends: polygons
        material:
            ambient: .5
            diffuse:
                texture: ./material/rock.jpg
                mapping: uv
                scale: 2.0
            specular: .1
```

### `amount`

Optative _number_ or _3D vector_. `number` or `[r,g,b]`. Defaults to `1`

```yaml
styles:
    wall:
        extends: polygons
        material:
            ambient: .5
            diffuse:
                texture: ./material/rock.jpg
                mapping: uv
                scale: 2.0
                amount: 0.5
            specular: .1
``` 