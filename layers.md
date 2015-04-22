*This is the technical documentation for the "layers" block in Tangram's scene file. For a conceptual overview of the way Tangram applies styles to data, see the [[Filters Overview]] and the [[Styles Overview]].*

####`layers`
The `layers` element is a required top-level element in the [[scene file]]. Individual layers are defined by a *layer name* under this element.

```yaml
layers:
    earth:
        ...
```

### layer name
Required _string_. Can be anything except the [[reserved keywords|yaml#reserved keywords]]. No default.

```yaml
layers:
    landuse:
        ...
```
## layer parameters

####`data`
Required parameter. Defines the beginning of a [data block](#data-parameters). Usable by top-level layers only. No default.
```yaml
layers:
    landuse:
        data: { source: osm }
```

####`filter`
Optional _object_ or _function_. No default.

A `filter` element may be included once in any layer or sublayer. Only features matching the filter will be included in that layer (and its sublayers). For more on the filtering system, see [[Filters Overview]].

```yaml
layers:
    roads:
        data: { source: osm }
        filter: { kind: highway }
```

####`style`
Required parameter. Defines the beginning of a [style block](#style-parameters). For style parameters, see the [[styling rules]] section.
```yaml
layers:
    landuse:
        data: { source: osm }
        style:
            ...
```

####sublayer name
Optional _string_. Can be anything except the [[reserved keywords|yaml#reserved keywords]]. No default.

Defines a _sublayer_. Sublayers can have all `layer` parameters except `data`, and can be nested. `style` and `filter` definitions are inherited, and match simultaneously – see the [[Filters Overview]].

```yaml
layers:
    landuse:
        data: { source: osm }
        filter: ...
        style: ...
        sublayer:
            filter: ...
            style: ...
        sublayer2:
            filter: ...
            style: ...
            subsublayer:
                filter: ...
                style: ...
```

#### `properties`
Optional parameter. Defines the beginning of a _properties block_. The `properties` block has one kind of sub-element: _custom properties_, which are a key-value pair. Keys can be anything except the _reserved keywords_.

Custom properties may be defined here for use in filter and shader effects. These properties may be accessed through the JavaScript API, or through filter and style functions with the `properties` keyword, as a convenient way to allow interactivity.

```yaml
buildings:
    properties:
        min-height: 30
        color: [.3, .3, .5]
    style:
        filter: function() { return feature.height > properties.min-height; }
        color: function () { return properties.color; }
```


## `data` parameters

####`source`
Required _string_, naming one of the sources defined in the [[sources]] block.

```yaml
data:
    source: osm
```

####`layer`
Optional _string_, naming a top-level named object in the source datalayer. In Mapzen's Vector Tile Service, this is a _FeatureCollection_. If a `layer` is not specified, the _layer name_ will be used.
```yaml
data:
    source: osm
    layer: buildings
```
The above `layer` refers to the below object:
```json
{"buildings":
    {"type":"FeatureCollection","features":[
        {"geometry":"..."}
    ]}
}
```
Because the _layer name_ is the same as the name of the GeoJSON object, the `data` object's `layer` parameter can be omitted.


## `style` parameters

See the [[styling rules]] section.