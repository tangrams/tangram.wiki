Tangram currently has four built-in _rendering styles_, which are methods of constructing and coloring geometry. Each style, process a specific type of **data** into the need 3D **geometry** (known as tessellation process) for then be render using a specific **shader** pipeline.

- polygons: tessellates and extrudes vector shapes into 3D geometries
- sprites: constructs a rectangle at a point location and colors it with a texture
- text: constructs billboards and textures to display text on a map
- points: marks points with a circular dot

These _styles_ are used as the foundation for all custom styling in Tangram, and are explicitly named in the scene file under the `styles` object, with the `extends` parameter:

```yaml
styles:
    buildings:
        extends: polygons
```

All four styles can accept polygonal, linear, and point data – the data will be drawn differently depending on the style.

## polygons
The *polygons* style requires a datasource containing coordinates connected by lines. If the lines start and stop at different places, it is an "open" shape, and will be tessellated as a line. If a sequence of lines connects back onto its own starting point, it is a "closed" shape, and can be extruded into a 3D shape.

#### `polygons` parameters
Styles which are extensions of the `polygons` style can take the following parameters:

* `texcoords`
* `animated`
* `blend`
* `materials` : see [[materials]]
* `shaders`: see [[shaders]]

#### `polygons` shader specs
The `polygons` style allows [[shaders]] to be written which take advantage of certain unique attributes and uniforms.

## sprites
The `sprites` style draws a rectangle at a coordinate. This is typically used to draw an icon at a point of interest.

#### `sprites` parameters
Styles which are extensions of the `sprites` style can take the following parameters:

````yaml
```

#### `sprites` uniforms

````yaml
```

## text
The `text` style is similar to the `sprites` style, in that it builds a rectangle at a point. However, instead of being colored with a custom texture, this style builds its own texture containing text.

The content of the text is based on a feature's parameter, specified in the scene file.

The style of the text is also specified in the scene file.

#### `text` parameters
Styles which are extensions of the `text` style can take the following parameters:

#### `text_source`
Defaults to "name", accepts other parameter name or function.

````yaml
```

## points
The `points` style is used to draw dots at points of interest. Like the `sprites` and `text` styles, it also builds a rectangle at a point, but colored with a special shader designed to draw a circle. The size and color of this circle can be specified in the scene file.

#### `points` parameters

```yaml
```