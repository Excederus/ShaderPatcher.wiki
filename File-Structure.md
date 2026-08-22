**Patches, Mappings and Transforms all share the same file structure - The only difference will be the actual values**

# Shared Structure
The yaml files should be structured using these:
- category
- concept
- variant

This is a hardcoded depth-limit, however variant is optional.

```yaml
waving:
  grass:
    short:
    tall:
  leaves:
  flower:
    small:
    tall:
```

This structure is **required** to be the same in Patches, Mappings and Transforms.