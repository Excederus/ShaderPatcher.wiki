**Mappings contain the targets that Shader Patcher looks for inside the properties files to know where to place the patches**

```yaml
waving:
  grass:
    _default: grass
    short: grass
    tall: tall_grass
  leaves: oak_leaves
  flower:
    small: poppy
    tall: sunflower
```

# Behavior
The example patch provides "sandy_grass" in the grass concept. Since no variant was provided it uses the default variant.
Shader Patcher will then search the property file for every occurence of exactly "grass" and put "examplemod:sandy_grass" into that TYPE.ID field.