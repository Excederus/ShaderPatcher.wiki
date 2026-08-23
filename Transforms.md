**Transforms contain transformations for specific concepts/variants that will be applied before patching to both Mappings and Patches**

```yaml
waving:
  grass:
    tall:
      - ":half=upper"
      - ":half=lower"
  flower:
    tall:
      - ":half=upper"
      - ":half=lower"
SSS:
  farmland:
    - ":moisture=0~7"
```

# Behavior
Transforms will transform any value in mappings and patches that match the concept/variant.
The "tall_blue_flower" from the patch example will be transformed into "tall_blue_flower:half=upper" and "tall_blue_flower:half=lower".

Additionally ranges are also supported - as seen with the farmland transform.
This would transform "special_farmland" into "special_farmland:moisture=0", "special_farmland:moisture=1", "special_farmland:moisture=2", ..., "special_farmland:moisture=7"