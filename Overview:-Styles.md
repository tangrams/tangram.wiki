Tangram makes use of four built-in "rendering styles", which are methods of constructing and coloring geometry:

- polygons
- sprites
- text
- points

These _styles_ are used as the foundation for all custom styling in Tangram, and are explicitly named in the scene file under the `styles` object, with the `extends` parameter:

```yaml
styles:
    buildings:
        extends: polygons
```

## styles



Many parameters and uniforms are common to numerous styles, but each style has its own unique capabilities.

## polygons
The *polygons* style requires a datasource containing coordinates connected by ways. If the ways are _closed shapes_, they can be extruded.

#### `polygons` parameters
Styles which are extensions of the `polygons` style can take the following parameters:

````yaml
1
2
3
```

#### `polygons` uniforms

````yaml
1
2
3
```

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
