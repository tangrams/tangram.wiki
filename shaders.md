*This is the technical documentation for Tangram’s Shader Injection per style. Shaders in it self are a bast topic, if you are new to GLSL language or GPU programming we recommend taking start by reading Patricio Gonzalez Vivo’s [The Book of Shaders](http://patriciogonzalezvivo.com/2015/thebookofshaders/). For a technical reference, see the [OpenGL ES Shading Language reference card](https://www.khronos.org/files/webgl/webgl-reference-card-1_0.pdf).*

# `shaders`

The `shaders` element is an optional element in a [[style]], defined as a top-level element under a _style name_. It defines several injection points on the main style shader.

According to their position on the engine pipeline, three different `shaders` parameters can be injected:

- `defines` - allows preprocessing switches to be set before shader compilation.
- `uniforms` - a shortcut block for defining _uniforms_.
- `blocks`:
	* `global`: allows the user to define global functions
	* `position`: modify the position
	* `normal`: modify the normal
	* `color`: modify the color before lighting
	* `filter`: modify the color after lighting

```yaml
styles:
    water:
        defines:
            EFFECT_GRAY: true
        uniforms:
            u_color: [.5, .5, .5]
            u_speed: 2.5
        shaders:
            blocks:
                global: |
            	    float getGrayscale(vec3 p) { return (p.r + p.g + p.b) / 3.0; }
                position: |
                    position.z *= (sin(position.z + u_time * u_speed) + 1.0);
                color: |
                    #ifdef EFFECT_GRAY
                        color.rgb = vec3(getGrayscale(u_color));
                    #endif
```

## `defines`
Optional parameter. Defines the start of a `defines`

“Defines” are GLSL preprocessor statements, which are injected into shader code at compilation time. The `defines` block allows you to set and define custom statements, useful for changing the functionality of a shader without modifying the shader code directly.

For more on defines, see [link](link).

```yaml
shaders:
    defines:
        EFFECT_NOISE_ANIMATED: true
```

The following is a list of reserved defines used by the Tangram Engine:

```
TEXTURE_COORDS
FEATURE_SELECTION
WORLD_POSITION_WRAP

TANGRAM_MATERIAL_EMISSION
TANGRAM_MATERIAL_EMISSION_TEXTURE
TANGRAM_MATERIAL_EMISSION_TEXTURE_UV
TANGRAM_MATERIAL_EMISSION_TEXTURE_PLANAR
TANGRAM_MATERIAL_EMISSION_TEXTURE_TRIPLANAR
TANGRAM_MATERIAL_EMISSION_TEXTURE_SPHEREMAP
TANGRAM_MATERIAL_AMBIENT
TANGRAM_MATERIAL_AMBIENT_TEXTURE
TANGRAM_MATERIAL_AMBIENT_TEXTURE_UV
TANGRAM_MATERIAL_AMBIENT_TEXTURE_PLANAR
TANGRAM_MATERIAL_AMBIENT_TEXTURE_TRIPLANAR
TANGRAM_MATERIAL_AMBIENT_TEXTURE_SPHEREMAP
TANGRAM_MATERIAL_DIFFUSE
TANGRAM_MATERIAL_DIFFUSE_TEXTURE
TANGRAM_MATERIAL_DIFFUSE_TEXTURE_UV
TANGRAM_MATERIAL_DIFFUSE_TEXTURE_PLANAR
TANGRAM_MATERIAL_DIFFUSE_TEXTURE_TRIPLANAR
TANGRAM_MATERIAL_DIFFUSE_TEXTURE_SPHEREMAP
TANGRAM_MATERIAL_SPECULAR
TANGRAM_MATERIAL_SPECULAR_TEXTURE
TANGRAM_MATERIAL_SPECULAR_TEXTURE_UV
TANGRAM_MATERIAL_SPECULAR_TEXTURE_PLANAR
TANGRAM_MATERIAL_SPECULAR_TEXTURE_TRIPLANAR
TANGRAM_MATERIAL_SPECULAR_TEXTURE_SPHEREMAP
TANGRAM_MATERIAL_NORMAL_TEXTURE
TANGRAM_MATERIAL_NORMAL_TEXTURE_UV
TANGRAM_MATERIAL_NORMAL_TEXTURE_PLANAR
TANGRAM_MATERIAL_NORMAL_TEXTURE_TRIPLANAR
TANGRAM_LIGHTING_VERTEX
TANGRAM_LIGHTING_FRAGMENT
TANGRAM_POINTLIGHT_ATTENUATION_EXPONENT
TANGRAM_POINTLIGHT_ATTENUATION_INNER_RADIUS
TANGRAM_POINTLIGHT_ATTENUATION_OUTER_RADIUS
TANGRAM_SPOTLIGHT_ATTENUATION_EXPONENT
TANGRAM_SPOTLIGHT_ATTENUATION_INNER_RADIUS
TANGRAM_SPOTLIGHT_ATTENUATION_OUTER_RADIUS
```

## `uniforms`
Optional parameter. Defines the start of a `uniforms` block.

Allows shortcuts for declaring globally-accessible _uniform_ variables, for use in the injection points for `global`, `position`, `normal`, `color` and `filter`  blocks.

Uniforms are declared as key-value pairs; types are inferred by the [[YAML]] parser, and the corresponding uniform declarations are injected into the shaders automatically.

```yaml
shaders:
    uniforms:
        u_color: vec3(.5, .5, .5)
        u_speed: 2.5
```

The following are default uniforms present on the _vertex_ and _fragment_ shaders:

```glsl
uniform mat4 u_model;
uniform mat4 u_modelView;
uniform mat3 u_normalMatrix;

uniform vec2 u_resolution;
uniform vec2 u_aspect;
uniform vec2 u_map_center;
uniform vec2 u_tile_origin;

uniform float u_meters_per_pixel;
uniform float u_map_zoom;
uniform float u_time;
```

The following _varyings_ are pass from the _vertex_ to the _fragment_ shader:

```glsl
varying vec4 v_position;
varying vec3 v_normal;
varying vec4 v_color;
varying vec4 v_world_position;

#if defined(TEXTURE_COORDS)
varying vec2 v_texcoord;
#endif
```

## `blocks`
Optional parameter. Here is where you can define at least one of the following blocks: `global`, `position`, `normal`, `color` and `filter`.

```yaml
shaders:
    blocks:
        global: …
        position: …
        normal: …
        color: …
        filter: …
```

The `blocks` element defines the `global`, `position`, `normal`, `color` and `filter` blocks, to be injected into the _vertex_ and/or _fragment_ shader before their compilation.

### `position`
Optional element. Defines the start of a `position` block, written in GLSL, which is injected into the _vertex_ shader.

This block has access to the `position` variable, which contains the position of the current vertex, and takes the form `vec3(x, y, z)`.

```yaml
blocks:
    position: position.z *= (sin(position.z + u_time) + 1.0);
```

### `global`
Optional parameter. Defines the start of a `global` block.

Defines uniforms and functions to be available globally (for both _fragment_ and _vertex_ shaders, to be used at the injection points for `position`, `normal`, `color` and `filter`  blocks).

```yaml
shaders:
		blocks:
    			global:
        			float getGrayscale(vec3 p) { return (p[0] + p[1] + p[2]) / 3.0; }
```

### `normal`
Optional element. Defines the start of a `normal` block, written in GLSL, which is injected into the _fragment_ shader.

This block has access to the `normal` variable, which takes the form `vec3(x, y, z)`.

```yaml
blocks:
    normal: |
				normal += vec3(sin(u_time)*0.5,cos(u_time)*0.5,1.);
				normal = normalize(normal);
```

### `color`
Optional element. Defines the start of a `color` block, written in GLSL, which is injected into the _fragment_ shader.

This block has access to the `color` variable, which takes the form `vec4(r, g, b, a)`. Lighting is applied after this `color` is set.

```yaml
blocks:
    color: color.rgb = vec3(1.0, .5, .5);
```

### `filter`
Optional element. Defines the start of a `filter` block, written in GLSL, which is injected into the _fragment_ shader.

This block has access to the `color` variable after lighting has been applied – it takes the form `vec4(r, g, b, a)`. 

```yaml
blocks:
    color: color.rgb = vec3(1.0, .5, .5);
```

# Appendix

## Materials specs in style shaders

According to the defined [[materials]] properties the following `uniform` and global variables are set:

```glsl
struct Material {
    #ifdef TANGRAM_MATERIAL_EMISSION
        vec4 emission;
        #ifdef TANGRAM_MATERIAL_EMISSION_TEXTURE
            vec3 emissionScale;
        #endif
    #endif

    #ifdef TANGRAM_MATERIAL_AMBIENT
        vec4 ambient;
        #ifdef TANGRAM_MATERIAL_AMBIENT_TEXTURE
            vec3 ambientScale;
        #endif
    #endif

    #ifdef TANGRAM_MATERIAL_DIFFUSE
        vec4 diffuse;
        #ifdef TANGRAM_MATERIAL_DIFFUSE_TEXTURE
            vec3 diffuseScale;
        #endif
    #endif

    #ifdef TANGRAM_MATERIAL_SPECULAR
        vec4 specular;
        float shininess;
        #ifdef TANGRAM_MATERIAL_SPECULAR_TEXTURE
            vec3 specularScale;
        #endif
    #endif


    #ifdef TANGRAM_MATERIAL_NORMAL_TEXTURE
        vec3 normalScale;
        float normalAmount;
    #endif
};

uniform Material u_material;
Material g_material = u_material;

vec4 g_light_accumulator_ambient = vec4(0.0);
vec4 g_light_accumulator_diffuse = vec4(0.0);
#ifdef TANGRAM_MATERIAL_SPECULAR
		vec4 g_light_accumulator_specular = vec4(0.0);
#endif
```

Also the following functions are define:

```glsl
vec4 getSphereMap (in sampler2D _tex, in vec3 _eyeToPoint, in vec3 _normal, in vec2 _skew );

vec3 getTriPlanarBlend ( in vec3 _normal );

vec4 getTriPlanar ( in sampler2D _tex, in vec3 _pos, in vec3 _normal, in vec3 _scale);

vec4 getPlanar ( in sampler2D _tex, in vec3 _pos, in vec2 _scale);
```