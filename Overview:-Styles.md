Tangram makes, right now, use of four built-in _rendering styles_, which are methods of constructing and coloring geometry. Each style, process a specific type of **data** into the need 3D **geometry** (known as tessellation process) for then be render using a specific **shader** pipeline.

- polygons: extrude vector maps into 3D geometries 
- sprites: transform lines on vector maps into 3D splines
- text: construct billboards and textures to display text on a map
- points: render point clouds on a map

These _styles_ are used as the foundation for all custom styling in Tangram, and are explicitly named in the scene file under the `styles` object, with the `extends` parameter:

```yaml
styles:
    buildings:
        extends: polygons
```

# Polygons style
The *polygons* style requires a datasource containing coordinates connected by ways. If the ways are _closed shapes_, they can be extruded.

## `polygons` parameters
Styles which are extensions of the `polygons` style can take the following parameters:

* `texcoords`
* `animated`
* `blend`
* `material` : see [[materials]]
* `shaders` (s??) : see [[shaders]]

````yaml
1
2
3
```

## `polygons` shader specs


## sprites
The *lines* style can be used on any datasource containing connected nodes, including closed shape data.

#### `sprites` parameters
Styles which are extensions of the `lines` style can take the following parameters:

````yaml
1
2
3
```

#### `sprites` uniforms

````yaml
1
2
3
```


## text
The *text* style can be used on nearly any datasource.

#### `text` parameters
Styles which are extensions of the `text` style can take the following parameters:

````yaml
1
2
3
```

#### `text` uniforms

````yaml
1
2
3
```
