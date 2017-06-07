# Docs generator tool

This tool generates docs from `examples/reference`.

The structure of `examples/reference` should be:

```
examples/
  reference/
    <function-name>/
      .property.yml
      <function-name>1/
        <function-name>1.rpde
      <function-name>2/
      ...
```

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