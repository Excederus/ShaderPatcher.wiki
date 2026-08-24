# Purpose
Mapping files tell Shader Patcher at which vanilla block, item or entity the patch values in the `patch file` should be inserted.

To achieve this the `MappingKey` across these files has to match, otherwise Shader Patcher does not know where to put the patch values.

# Example
ExampleMod wants to add support for these blocks:
- `example_grass`
- `example_tall_grass`
- `example_flower_1`
- `example_flower_2`
- `example_glass`
- `example_glass_pane`
- `example_leaves`
- `example_blue_candle`

