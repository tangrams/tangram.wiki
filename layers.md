*This is the technical documentation for the "layers" block in Tangram's scene file. For a conceptual overview of the data and styles systems, see [[Overview: Datasources]] and [[Overview: Styles]].*

####`layers`
The `layers` element is a required top-level element in the [[scene file]]. Individual layers are defined by a *layer name* under this element.

```yaml
layers:
    earth:
        ...
```

### layer name
Required _string_. Can be anything except the [[reserved keywords]]. No default.

```yaml
layers:
    landuse:
        ...
```
## layer parameters

####`data`
Required parameter. Defines the beginning of a [data block](#data-parameters).
```yaml
layers:
    landuse:
        data: { source: osm }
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
Optional _string_. Can be anything except the [[reserved keywords]]. No default.

Defines a _sublayer_. Sublayers can have all `layer` parameters except `data`, and can be nested. `style` and `filter` definitions are inherited, and match simultaneously – see the [[matching|Overview: Matching]] overview.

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


## `data` parameters

####`source`
Required _string_, naming one of the sources defined in the `sources` block.

```yaml
layers:
    earth:
        data:
            source: osm
```

####`layer`
Optional _string_, naming a top-level named object in the source datalayer. In Mapzen's Vector Tile Service, this is a _FeatureCollection_. If a `layer` is not specified, the _layer name_ will be used.
```yaml
layers:
    buildings:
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