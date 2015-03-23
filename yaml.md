YAML is an object-based data format with a flexible structure. Its specification includes a huge array of crazy abilities, but we only use a few of them.

Here are the most important YAML features to know about when writing Tangram scene files.

# data types

YAML's structure is made up of _mappings_, known elsewhere as _key/value pairs_ – we usually call these "parameters".

```yaml
parameter: value
```

When nested, YAML calls this a _collection_ – we usually call it an "element":
```yaml
element:
    parameter1: value
    parameter2: value
```

At a given level, key names must be unique.

```yaml
element:
    parameter1: value
    parameter1: value # not allowed, parameter name is repeated
```

A parameter can't also be an element:
```yaml
# THIS WON'T WORK
parameter: value
    subparameter: value
```

In this documentation, we generally describe multi-level elements as "objects". In other words, top-level objects are made up of elements, but both can have parameters.

# object syntax

YAML supports two kinds of syntax when writing nested objects: _whitespace syntax_ and _bracket syntax_.

####whitespace syntax

_Whitespace syntax_ requires that each level of an object be indented with spaces – any number of spaces is allowed, as long as it's consistent throughout the file. It is relatively easy to read, though it typically takes up more space.

Note that an element can't be both a key and an object 

```yaml
object:
    subobject:
        attribute1: value1
        attribute2: value2
    subobject2:
        attribute1: value1
        attribute2: value2
```

#### bracket syntax
Here is the same object as the first example above, written in the more compact _bracket syntax_:
```yaml
object1: { subobject1: { attribute1: value1, attribute2: value2 }, subobject2: { attribute1: value1, attribute2: value2 } }
```

In some cases, this syntax may be harder to read, but it's usually fine for shorter objects, or patterns which are repeated frequently:

```yaml
roads:
    data: { source: local, filter: roads }
```

#### Syntax examples
For further examples, check out our many fine [demos](https://github.com/tangrams?query=demo)!

# lists

Lists are written differently in each of the above syntax styles.

#### whitespace lists
```yaml
object:
    attribute:
        - item 1
        - item 2
        - item 3
```

####bracket lists
```yaml
object: { attribute: [ item1, item2, item3 ] }
```
# syntax mixing

_Whitespace syntax_ can enclose _bracket syntax_, but not the other way around – once you start an object in _bracket syntax_, you have to finish it before you can move back into _whitespace syntax_.

```yaml
object:
    attribute: { [ item1, item2, item3 ] }

object:
    attribute:
        - item1
        - item2: { subattribute1: value1, subattribute2: value2 }
        - item3

# THIS WILL NOT WORK
object: { attribute:
    - item1
    - item2
    - item3
```

# duck typing

You don't have to specify data types, YAML calls 'em like it sees 'em, and passes those typed values along to wherever they're going:

```yaml
5 # that's an int.
5.2 # that's a float.
duck # obviously a string
5.2 ducks # mixed-type => string
[1.0, .5, .75] # array of floats (aka a parade)
```

####Code? Code!
We look for strings starting with `function` and pass those to the style builder as JavaScript.
```yaml
# Single-line Javascript example:
style:
    color: [0.5, 0.5, 0.5]
    width: function () { return 2.5 * Math.log(zoom); }
```

# multiline strings

One of the reasons we chose YAML is its ability to handle multi-line strings with a minimum of fuss. In _whitespace syntax_ only, start an attribute's value with a "pipe" character (`|`) followed by a newline, and everything that isn't indented _less_ after that will be treated as a single string value, newlines included:

```yaml
object:
    attribute: |
        This is my multi-line string.
        There are many like it,
        But this one is mine.

        It even has an empty line!
        Sublime.

          Indents don't matter
            As long as they don't
                start at the parent's level
                        or less.
```

This lets us put code straight into an attribute value, and it still looks like code:

```yaml
# Multi-line Javascript example:
style:
    color: [0.5, 0.5, 0.5]
    width: |
        function () {
          return 2.5 * Math.log(zoom);
        }

# GLSL Example:
elevator:
    extends: polygons
    animated: true
    shaders:
        blocks:
            position: |
                // Elevator buildings
                if (position.z > 0.01) {
                    position.z *= (sin(position.z + u_time) + 1.0);
                }
```
# Comments

```yaml
# This is a YAML comment.
# There is no way to write block comments in YAML, sorry.

# To quote http://stackoverflow.com/questions/2276572/how-do-you-do-block-comment-in-yaml:

# If you want to write
# a block-commented Haiku
# you'll need three pound signs
```

Bear in mind that in multi-line strings, pound signs lose their ability to comment code! You'll have to use the comment convention in whatever language you're writing. (This can be a pain when using auto-commenting in text editors.)

# JSON compatibility

YAML's capabilities are officially a superset of JSON, which makes conversion between the two formats a cinch.