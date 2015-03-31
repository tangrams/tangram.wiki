Tangram is designed to work with vector tiles in a number of formats. Data sources are specified in the `sources` block of Tangram's scene file. Once a datasource is specified, **filters** allow you to style different parts of your data in different ways.

The Tangram scene file uses filters in two ways: as top-level **layer filters** and lower-level **subfilters**.

## Layer filters

Vector tiles typically contain top-level structures which can be thought of as "layers" – inside a GeoJSON file, these would be the _FeatureCollection_ objects. Tangram's top-level filter allows you to split the data by layer, by matching against the layer name:

```yaml
layers:
    roads:
        data:
            source: osm
            layer: roads
        style: ...
```

Specifying `layer: roads` in the `data` block matches this GeoJSON object:

```json
{"roads":
    {"type":"FeatureCollection","features":[
        {"geometry":"..."}
    ]}
}
```
If a `layer` filter is not specified, Tangram will attempt to use the _layer name_ as the filter. In this case, the layer name "roads" will match, so the `filter` line can be omitted:

```yaml
layers:
    roads:
        data:
            source: osm
        style: ...
```

Now all styles in the "roads" layer will apply only to data matching the filter.

## Subfilters

Once a top-level filter has been applied, subfilters can be applied, to further narrow down the data of interest:

```yaml
layers:
    roads:
        data:
            source: osm
            layer: roads
        filter:
            kind: highway
        style: ...
```

Specifying a filter at this level means that only roads with the attribute "kind" and value "highway" will pass through to the styles.

#### Sublayer filters

A filter can also be applied to a sublayer:

```yaml
layers:
    roads:
        data: { source: osm }
        style: ...
        highway:
            filter:
                kind: highway
            style: ...
```

Here, a sublayer named `highway` is declared, with its own `filter` and `style`. With this setup, the first `style` block will apply to all roads, and the second `style` block will apply only to roads which match `kind: highway`.

#### Inheritance

Because higher-level filters continue to apply at lower levels, higher-level styles will be inherited by lower levels, unless the lower level explicitly overrides it.

#### Matching collisions

In some cases, filters at the same level may return overlapping results:

```yaml
layers:
    roads:
        data: { source: osm }
        highway:
            filter: { kind: highway }
            style: { color: red }
        bridges:
            filter: { kind: bridge }
            style: { color: blue }
```

With this style, if any section of road is both a "highway" and a "bridge", it will match twice. Because YAML technically has an "orderless" structure, in the case of collisions there's no guarantee that one style will consistently be shown over another.