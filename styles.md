*This is the technical documentation for Tangram's styling system. For a conceptual overview of the styling system, see [[Overview: Styles]].*

####`styles`
The `styles` element is an optional top-level element in the [[scene file]]. Individual styles are defined by a *style name* under this element.

```yaml
styles:
    plain:
        extends: polygon
```

### style name
Required _string_. Can be anything except the [[reserved keywords]]. No default.

```yaml
styles:
    buildings:
        extends: polygons
```
## style parameters

####`extends`
Required _string_, naming one of the available style objects. Tangram's built-in styles are `polygons` and `sprites`. No default.
```yaml
styles:
    geo:
        extends: polygon
    sprites:
        extends: sprites
```

####`animated`
Optional _boolean_, `true` or `false`. When `true`, the renderer will attempt to redraw the style every frame.
```yaml
styles:
    water:
        extends: polygon
        animated: true
```

####`blend`
Optional _string_, one of `add` or `multiply`. When set, polygons drawn with this style will be composited into the scene using the method specified, for a semi-transparent effect. Polygons composited with `add` will tend to accumulate toward white, and `multiply` will tend to acculumate toward black.
```yaml
styles:
    glass:
        extends: polygon
        blend: multiply
```

####`texcoords`
Optional _boolean_, `true` or `false`. When `true`, the geometry will be assigned texture coordinates, for use with `material`s which use `texture`s.

Note that `texture` objects must be accompanied by a `mapping` parameter – for more, see the [[texture]] entry.
```yaml
styles:
    monsters:
        extends: sprites
        texcoords: true
```

####`shaders`
Optional _string_. Begins the shaders definition object. For more on materials, see the [[shaders technical reference|shaders]].

```yaml
styles:
    buildings:
        extends: polygons
        shaders:
            blocks:
            ...
```

####`material`
Optional parameter. Starts a material definition block. For more on materials, see the [[materials technical reference|materials]].

```yaml
styles:
    landuse:
        extends: polygons
        material:
            blocks:
            ...
```