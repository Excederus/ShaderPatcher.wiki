**Patches contain the actual modded blocks/items/entities that Shader Patcher should patch into the shaderpacks.**

```yaml
waving:
  grass:
    - sandy_grass
  leaves:
    - rainbow_leaves
  flower:
    small:
      - blue_flower
    tall:
      - tall_blue_flower
```

# Behavior
To make writing patches easier the modid usually required before a value is prepended during parsing from the filename.
For example "sandy_grass" will be parsed into "examplemod:sandy_grass" automatically, when the filename contains the modid "examplemod".