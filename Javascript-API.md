*This is the technical documentation for Tangram's JavaScript API.*

In the process of constructing the web map, Tangram mirrors much of the structure of the scene file in JavaScript objects, accessible via the browser's command line and from other loaded JavaScript libraries and scripts.

#### `scene`

`window.scene` is the top-level JavaScript object created by Tangram to store the scene graph. It is also referencable in the console as simply `scene`.

Apart from a number of esoteric functions and properties, there are a few you'll probably be most interested in:

#### `scene.config`
This contains the JavaScript version of the scene file:
```javascript
Object {cameras: Object, lights: Object, background: Object, styles: Object, sources: Object…}
```

Each object contains JavaScript objects which correlate to each top-level element's subelements and attributes, including implied defaults for values which are assigned them.

```javascript
scene.config.cameras: Object {perspective: Object, isometric: Object, flat: Object, central_park: Object}
```


#### `scene.tiles`
This stores the tracked tiles currently in memory.

```javascript
Object {19294/24642/16: Tile, 19293/24642/16: Tile, 19294/24641/16: Tile, 19294/24643/16: Tile, 19295/24642/16: Tile…}
```


#### full list
This is the full list of `scene` object properties:

```
active_styles
allow_cross_domain_workers
animated
background
bounds_meters
building
camera
canvas
center
center_meters
center_tile
config
config_serialized
config_source
container
css_size
debug
device_pixel_ratio
device_size
dirty
frame
gl
initialized
initializing
last_render_count
last_tile_set_load
last_zoom
lights
logLevel
meters_per_pixel
modelMatrix
modelMatrix32
modelViewMatrix
modelViewMatrix32
next_worker
normalMatrix
normalMatrix32
num_workers
order
panning
postUpdate
preserve_tiles_within_zoom
preUpdate
queued_tiles
render_count
render_loop
renderable_tiles
renderable_tiles_count
renderLoop
selection
selection_map_size
selection_map_worker_size
sources
start_time
styles
subscribe
texture_listener
tile_set_loading
tiles
trigger
undefined
unsubscribe
unsubscribeAll
view_aspect
viewport_meters
visible_tiles
worker_url
workers
zoom
zooming
```
