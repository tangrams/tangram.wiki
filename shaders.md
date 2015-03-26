*This is the technical documentation for Tangram's shader block. For a more in-depth introduction to the world of GLSL shaders, we recommend our own Patricio Gonzalez Vivo's [The Book of Shaders](http://patriciogonzalezvivo.com/2015/thebookofshaders/). For a full technical reference, see the [OpenGL shader technical reference](https://www.opengl.org/sdk/docs/man/).*

####`shaders`

The `shaders` element is an optional element in a [[style]], defined as a top-level element under a _style name_. It defines the start of the shader block.

The `shaders` block allows four elements to be defined:

 - `globals` - defines global variables used by the shaders, including _uniforms_ and _functions_.
 - `uniforms` - a shortcut block for defining _uniforms_.
 - `defines` - allows preprocessing switches to be set before shader compilation.
 - `blocks` - defines the `color` and `position` blocks, which become the _fragment_ and _vertex_ shaders.

```yaml
styles:
    water:
        defines:
            EFFECT_GRAY: true
        globals:
            float getGrayscale(vec3 p) { return (p[0] + p[1] + p[2]) / 3.0; }
        uniforms:
            u_color: vec3(.5, .5, .5)
            u_speed: 2.5
        shaders:
            blocks:
                color: |
                    #if EFFECT_GRAY:
                        color.rgb = getGrayscale(u_color);
                    #endif
                position: position.z *= (sin(position.z + u_time * u_speed) + 1.0);
```

## shaders elements

#### globals
Optional parameter. Defines the start of a `globals` block.

Defines uniforms and functions to be available globally (for both fragment and vertex shaders, aka the `color` and `position` blocks).

```yaml
shaders:
    globals:
        float getGrayscale(vec3 p) { return (p[0] + p[1] + p[2]) / 3.0; }
```

#### uniforms
Optional parameter. Defines the start of a `uniforms` block.

Allows shortcuts for declaring globally-accessible _uniform_ variables, for use in the `color` and `position` blocks.

Uniforms are declared as key-value pairs; types are inferred by the [[YAML]] parser, and the corresponding uniform declarations are injected into the shaders automatically.

```yaml
shaders:
    uniforms:
        u_color: vec3(.5, .5, .5)
        u_speed: 2.5
```

#### defines
Optional parameter. Defines the start of a `defines` block.

"Defines" are GLSL preprocessor statements, which are injected into shader code at compilation time. The `defines` block allows you to set and define custom statements, useful for changing the functionality of a shader without modifying the shader code directly.

For more on defines, see [link](link).

```yaml
shaders:
    defines:
        EFFECT_NOISE_ANIMATED: true
```

#### blocks
Required parameter. Must contain at least one of `color` or `position`.

```yaml
shaders:
    blocks:
        color: ...
        position: ...
```

## blocks parameters

The `blocks` element defines the `color` and `position` blocks, which are passed to the shader compiler where they become the "fragment" and "vertex" shaders, respectively.

Both blocks have access to the `u_time` uniform.

#### `color`
Optional element. Defines the start of a `color` block, written in GLSL, which becomes the "fragment" shader.

This block has access to the `color` variable, which holds the takes the form `vec4(r, g, b, a)`.

```yaml
blocks:
    color: color.rgb = vec3(1.0, .5, .5);
```

#### `position`
Optional element. Defines the start of a `position` block, written in GLSL, which becomes the "vertex" shader.

This block has access to the `position` variable, which contains the position of the current vertex, and takes the form `vec3(x, y, z)`.

```yaml
blocks:
    position: position.z *= (sin(position.z + u_time) + 1.0);
```
