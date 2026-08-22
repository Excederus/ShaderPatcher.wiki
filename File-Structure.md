**Patches, Mappings and Transforms all share the same file structure - The only difference will be the actual values**

# Shared Structure
The yaml files should be structured using these:
- category
- concept
- variant

**This is a hardcoded depth-limit**

```yaml
waving:
  grass:
    _default:
    short:
    tall:
  leaves:
  flower:
    small:
    tall:
```

This structure is **required** to be the same in Patches, Mappings and Transforms.

# Variants
Variants are optional - as seen with the leaves concept not having any

Variants additionally support a default variant - as seen in the grass concept.
If a patch lists values in a concept without using variant then the default variant will be used.