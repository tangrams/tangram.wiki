*This is the technical documentation for Tangram’s materials. For a conceptual overview of the material system, see [[Overview: Materials]].*

#### `material`

Optional parameter. Begins a material block under a named [[style|styles]].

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

## material properties

#### `diffuse`

Optional parameter. _number_, `[R, G, B]`, `hex-color`, `css color name`, or _texture_. Numerical values go from `0` to `1`. Defaults to the geometry's `color` value. 

```yaml
styles:
    red-wall:
        extends: polygons
        material:
            diffuse: red 
```


#### `ambient` 
Optional parameter. _number_, `[R, G, B]`, `hex-color`, `css color name`, or _texture_. Numerical values go from `0` to `1`. Defaults to the `diffuse` value. 

```yaml
styles:
    surface:
        extends: polygons
        material:
            ambient: .7
```

#### `specular`

Optional parameter. _number_, `[R, G, B]`, `hex-color`, `css color name`, or _texture_. Numerical values go from `0` to `1`. Defaults to `[1.0, 1.0, 1.0]`.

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

#### `shininess`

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

#### `normal`

Optional parameter. Begins a `normal` texture block. Requires `texture` and `mapping` parameters. All the mapping parameters may be applied to this object except `mapping: spheremap`. No default.

```yaml
material:
    ambient: .7
    normal:
        texture: materials/bricks.png
        mapping: uv
```

### Texture parameters

`ambient`, `diffuse` and `specular` properties can be defined with a texture map instead of a color. For that you need to set the `texture` url path and a `mapping` mode.

#### `texture`

Optional _string_, defining a _path_ `"complete/texture/url.png"`. No default.

```yaml
material:
    ambient: .7
    diffuse:
        texture: ./material/sky.jpg
        mapping: spheremap
```

#### `mapping`
Optional _string_. `uv`, `planar`, `triplanar`, `spheremap`. Defaults to `spheremap`.

`spheremap` does not work with `normal` maps.

```yaml
material:
    diffuse:
        texture: ./material/rock.jpg
        mapping: uv
```

#### `scale`

Optional _number_ or _2D vector_. `number` or `[x,y]`. Defaults to `[1,1]`.

Sets a scaling value for the texture.

```yaml
material:
    diffuse:
        texture: ./material/rock.jpg
        mapping: uv
        scale: 2.0
```

#### `amount`

Optional _number_ or _3D vector_. `number` or `[r,g,b]`. Defaults to `1`.

This value is a multiplier on the effect of the texture – it can be thought of as the texture's opacity.

```yaml
material:
    ambient: .5
    diffuse:
        texture: ./material/rock.jpg
        mapping: uv
        scale: 2.0
        amount: 0.5
``` 