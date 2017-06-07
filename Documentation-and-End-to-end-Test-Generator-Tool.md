This tool generates docs and e2e test cases from `examples/reference`.

## Reference structure

The structure of `examples/reference` should be:

```
examples/
  reference/
    <function-name>/
      .property.yml
      <function-name>1/
        .test.yml
        <function-name>1.rpde
      <function-name>2/
      ...
```

## YML file structure

### .property.yml

The structure of .property.yml, see [examples/reference/arc/.property.yml](https://github.com/gaocegege/Processing.R/blob/e42be9fe600791a86faa3eb0f977b6ae317f40a7/examples/reference/arc/.property.yml) as a example: 

```yml
category: <category of the functino>
subcategory: <subcategory of the function>
description: <descriptinon of the function>
syntax: <syntax of the function>
parametes:
  - label: <name of the parameter>
    description: <description of the parameter>
  - ...
related:
  - <name of related function>
  - ...
```

## .test.yml

```yml
test:
  reference: <URL to the png of the example>
```

## Categories and subcategories

These are taken from the [Processing Reference](https://processing.org/reference/). They are:

-  Structure
-  Environment
-  Data
	-  Primitive
	-  Composite
	-  Conversion
	-  String Functions
	-  Array Functions
-  Control
	-  Relational Operators
	-  Iteration
	-  Conditionals
	-  Logical Operators
-  Shape
	-  2D Primitives
	-  Curves
	-  3D Primitives
	-  Attributes
	-  Vertex
	-  Loading & Displaying
	-  Input
	-  Mouse
	-  Keyboard
	-  Files
	-  Time & Date
-  Output
	-  Text Area
	-  Image
	-  Files
-  Transform
-  Lights, Camera
	-  Lights
	-  Camera
	-  Coordinates
	-  Material Properties
-  Color
	-  Setting
	-  Creating & Reading
-  Image
	-  Loading & Displaying
	-  Textures
	-  Pixels
	-  Rendering
	-  Shaders
-  Typography
	-  Loading & Displaying
	-  Attributes
	-  Metrics
-  Math
	-  Operators
	-  Bitwise Operators
	-  Calculation
	-  Trigonometry
	-  Random
-  Constants
