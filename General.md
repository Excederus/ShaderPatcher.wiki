**Across all patches/mappings/transforms some general rules apply**

## Folder/File locations
You can use these locations to add patches:
- ~/config/shaderpatcher/... (for modpack developers)
- ~/assets/modid/shaderpatcher/... (for mod developers)

In both cases the "shaderpatcher" folder needs to contain the sub-folders "mappings", "patches" and "transforms" (for the config path these are automatically generated)

## Filenames
Patches, Mappings and Transforms follow this filename schema: type.modid.yaml
- type can be "block", "item" or "entity" (this split is mandatory, files that do not have a type will be rejected)
- modid has to be the mod this patch is for (this will also be used to prepend the modid to the values inside the file)
- yaml is the file extension (yml is also supported)
- "_default" may also be used as a modid to provide a fallback when a modid-specific file could not be found

## Default files
Default files are fallbacks for when a file for a specific modid is not provided - Shader Patcher already comes bundled with default mappings and transforms for blocks (might get expanded to items and entities)
- Default files are only allowed for Mappings and Transforms (default patches are not and will be rejected by Shader Patcher during loading stage)
- Additionally mods are not allowed to provide default files (this ensures default values don't break for other mods - Shader Patcher will also reject any default files provided by other mods)
- Modpack Developers are allowed to provide default files (however default patches are still not allowed and will be rejected)

## Priority
To ensure proper patching and prevent patching the same mod multiple times a strict priority is enforced.
- Low Priority: Bundled files
- Medium Priority: Mod files
- High Priority: Modpack files

Additionally mod-specific files take priority over default files.

### Example
Bundled Files:
- Default Block Mappings
- Default Block Transforms
- Regions Unexplored Block Patch

Mod Files (Assume Biomes O' Plenty and Regions Unexplored added support):
- Biomes O' Plenty Block Mappings
- Biomes O' Plenty Block Patch
- Regions Unexplored Block Transforms
- Regions Unexplored Block Patch

Modpack Files:
- Default Block Mappings
- Biomes O' Plenty Block Mappings
- Biomes O' Plenty Block Patch

In this scenario the final files that will be used for patching are:
- BUNDLED Default Block Transforms
- MODPACK Default Block Mappings
- MOD Regions Unexplored Block Transforms
- MOD Regions Unexplored Block Patch
- MODPACK Biomes O' Plenty Block Mappings
- MODPACK Biomes O' Plenty Block Patch

The Biomes O' Plenty Patch will use the Biomes O' Plenty Mappings and Default Transforms.
The Regions Unexplored Patch will use the Default Mappings and Regions Unexplored Transforms.

## Other
Mods are only allowed to add support for their own modid. If Biomes O' Plenty tried to provide a file for Regions Unexplored, Shader Patcher will reject that file because the modid doesn't match.

If a Shaderpack already added support for a mod, then the patch for that mod will be skipped during patching stage.