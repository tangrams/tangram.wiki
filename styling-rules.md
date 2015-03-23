*This is the technical documentation for Tangram's styling system. For a conceptual overview of the styling system, see [[Overview: Styles]].*

####`style`
The `style` element is a required element in the [[layer]] and [[sublayer|layer#sublayers]] elements. It defines the beginning of a style block.There can be only one `style` per `layer` or sublayer.

Rules defined in `style` blocks will descend into any sublayers.

*Note*: This is not to be confused with the [[styles]] element, which is a top-level element in the scene file used to define _materials_ and _shaders_.

```yaml
layers:
    water:
        data: { source: osm }
        style:
            ...
```

## style parameters

####`name`
Optional _string_, naming a style defined in the [[styles]] block. Any style named here will be applied after and using the parameters defined in the `style` block. For more on this interaction, see [[Overview: Materials]] and [[Overview: Shaders]].
```yaml
layers:
    water:
        style:
            name: normalripples
            ...
```

####`order`
Required _number_ or _function_. No default.

Sets the drawing order of the layer, to be used in case of depth collisions. Higher-ordered layers will be drawn over lower-ordered layers. This value inherits _additively_ to any _sublayers_.

```yaml
layers:
    roads:
        style:
            order: 1
        sublayer:
            style:
                order: .5   # this layer's order is now 1.5
```

####`interactive`
Optional _boolean_ or _function_ returning `true` or `false`. Default is `false`.

When `true`, activates _Feature Selection_ – this will display a small popup with the name of the feature under the cursor, if it exists.

```yaml
layers:
    landuse:
        data: { source: osm }
        style:
            interactive: true
            ...
```

####`visible`
Option _boolean_ or _function_ returning `true` or `false`. Default is `true`.

Sets the visibility of the layer. Handy for manipulation via the [[JavaScript API]], or for testing.

```yaml
layers:
    landuse:
        data: { source: osm }
        style:
            visibility: false
            ...
```

####`filter`
Optional _object_ or _function_. Only features matching the filter will be passed to the `style` rules. No default.

For more on the filtering system, see [[Overview: Filtering]].

```yaml
layers:
    roads:
        style:
            filter: { kind: highway }
            style:
                ...
```

####`color`

Optional RGB _[number, number, number]_, _hexcolor_, _web color name_, _stops_, or _function_ returning a vec(3). RGB value range is 0-1. Default is `[1.0, 1.0, 1.0]`.

Specifies the vertex color of the feature. This color will be passed to any active shaders and used in any light calculations as "color".

```yaml
...
    style:
        color: [.7, .7, .7]
```

```yaml
...
    style:
        color: red
```

```yaml
...
    style:
        color: '#ff00ff'
```

```yaml
...
    style:
        color: function() { return vec3(zoom, .5, .5); }
```

####`width`
Optional _number_, _stops_, or _function_, in meters `m` or pixels `px`. No default. Default units are `m`.

Sets the width of any `outline` or other linear feature such as roads.

```yaml
layers:
    roads:
        style:
            filter: { kind: highway }
            style:
                color: '#35b0cc'
                width: 
                ...
```

####`outline`
Optional element. Defines the start of an outline style block.

Can take the `style` parameters `color` and `width`, as defined above.

## outline parameters

####`cap`
Optional _string_, one of `butt` or `round`. Default is `butt`.

Sets the shape of the ends of lines drawn with the line polygon style.

```yaml
layers:
    roads:
        style:
            outline:
                cap: round
                ...
```

####`join`
Optional _string_, one of `butt`, `round`, or `mitre`. Default is `butt`.

Sets the shape of joints in multi-segment lines drawn with the line polygon style. 

```yaml
layers:
    roads:
        style:
            outline:
                join: round
                ...
```
