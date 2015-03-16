The scene file is a [YAML](http://en.wikipedia.org/wiki/YAML) document which organizes all of the elements that make up your map. YAML is a data format similar in many ways to JSON, but it has a few unique features which we thought made it friendly and easy to use for our purposes.

Here's a very simple scene file:

```yaml
sources:
    osm:
        type: GeoJSONTileSource
        url:  http://vector.mapzen.com/osm/all/{z}/{x}/{y}.json

layers:
    earth:
        data: { source: osm, layer: earth }
        style: { order: 0, color: green }
    water:
        data: { source: osm, layer: water }
        style: { order: 1, color: blue }
```

To create a map, the scene file requires:

- a data source
- data interpretation rules (filters)
- styling rules

In the example above, all three elements are included – this will produce a (very simple) map!


