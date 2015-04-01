# Shaders

## intro

The world of graphics shaders is vast and arcane. It has been the exclusive domain of demoscene and video game coders for decades. We want to bring this world to casual mappers, to harness the power of the GPU in service of cooler-looking and more useful maps.

The basic idea is this: your screen has lots of pixels which all need to be updated many times a second. For many years this job was handled by CPUs, but CPUs are designed to do one thing at a time, and as computer games and other graphics-heavy applications became more sophisticated, CPUs were no longer up to the task.

Arcade games had been using a separate chip called a GPU (graphical processing units) to handle pixel-drawing separately from the CPU since the 70s. GPUs are very good at doing one simple things many times at once they run a simple program called a “shader” for every pixel on your screen simultaneously, many times a second.

GPUs started migrating to PCs in the 80s, and by the 90s were very common. Today nearly every PC, laptop, and phone has a graphics chip on it, and they all run shaders.

This “shaders” are code using a “shading language” in our case, the openGL shader language or GLSL. Learning to code in this programing language have his own particularities because of it parallel nature. If you are new to it we encourage you to check [The Book of Shaders](thebookofshaders.com), a easy step-by-step introduction to GLSL programming.

## Shaders inside Tangram

Each one of the [[styles|styles-overview]] on Tangram is related to both a geometry builder and a shader. The geometries that builders produce (from incoming data source) is formatted in a specific way and pushed to the GPU where the shader receive it, processed and display it. This series of process and steps is know as pipeline.

### Geometry Builders

```json
{
    "geometry": {
         "type": "Polygon",
         "coordinates": [
             [
                [ -74.017923, 40.711239 ],
                [ -74.017853, 40.711423 ],
                [ -74.017079, 40.711252 ],
                [ -74.017149, 40.711069 ],
                [ -74.017923, 40.711239 ]
             ]
         ]
    },
    "type": "Feature",
    "id": "76abbd6eea",
    "properties": {
        "name": "Gateway Plaza 400",
        "height": 88
    }
} 
```

In this step the data coming from the data source is located on a mercator projection, extruded and tessellated.

![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/default-pipeline/geometry-builder.jpg)

### Shader

The Tangram Engine is design to let the user interact and modify this pipeline in specific points. In order to customize your own shaders is important first to know what this pipeline looks like and where you can change things.

![](https://raw.githubusercontent.com/tangrams/tangram-docs-assets/gh-pages/default-pipeline/shader.jpg)

Looking closely to the steps on the previous diagram you will note red arrows that correspond to the *position*, *normal*, *color* and *filter* steps. Those steps are moments where the user can add a `block` of code.

There is another `block` type you can add call `global`. Global is a place to add **functions** and **global variables** that you may need.

Beside blocks you will probably need to *define* macros or pass *uniforms*. You can do that with the following higher layer properties.

* `defines`: let’s you define GLSL macros. 

```glsl
shaders:
    defines:
        EFFECT_NOISE_ANIMATED: true
```

* `uniforms`: let’s you pass uniforms of different types. Ex: 

```glsl
shaders:
    uniforms:
        u_color: vec3(.5, .5, .5)
        u_speed: 2.5
```