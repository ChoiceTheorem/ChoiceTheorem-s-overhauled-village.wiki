# Configuration Guide

CTOV allows you to customize village generation through three different methods, depending on whether you prefer a graphical interface, text-based config files, or advanced data pack overrides.
## Method 1: In-Game Configuration (Mod-Based)

The easiest way to configure CTOV is using the built-in settings provided for each platform.
### For Fabric Users
CTOV utilizes Cloth Config and AutoConfig to provide a graphical menu.

Requirements: You must have [Cloth Config API](https://www.curseforge.com/minecraft/mc-mods/cloth-config) installed.

### For NeoForge Users
CTOV uses the standard NeoForge Config System.

File Location: Settings are saved in config/ctov-common.toml.

### What you can change:
* Toggle Generations: Enable or disable Small, Medium, or Large villages and Pillager Outposts.
* Village Pool: Select exactly which village types (e.g., beach, jungle, mesa) are allowed to generate.
* Spawn Weights: Adjust the relative spawn chance for different village sizes. For example, you can set largeVillageWeight to 0 to prevent them entirely.

## Method 2: Additional configs mods
From 1.19+, Sparse Structures mod [[Download]](https://modrinth.com/mod/sparsestructures) can be used for setting village frequency. Noted that CTOV and vanilla villages will be affected by your config.
## Method 3: The Datapack Method
How to use this datapack:

Download this and edit data/minecraft/worldgen/structure_set/village.json or pillager.json

Do not changes anything in "structure"

Scroll down to the bottom of the file edit only these values

The numbers here are in chunks.
* "spacing" is the maximum distance between two structure in the set
* "separation" is the minimum distance between two structure in the set
On average, the distance is around an average of two two values.
Left others as is.

Example

``` 
"placement": {
     "type": "minecraft:random_spread",
     "salt": 165745296,
     "frequency_reduction_method": "legacy_type_1",
     "frequency": 0.2,
     "exclusion_zone": {
             "other_set": "minecraft:village",
             "chunk_count": 10
         },
         "spacing": 32,
         "separation": 8
     }
```
Rezip the file as needed and install the datapack as a datapack along with the main mod/datapack.

For Minecraft 1.19:
https://www.mediafire.com/file/vz6n36i9m71ihfj/ctov-frequency-config-1.19.zip/file

For Minecraft 1.20-1.21:
https://www.mediafire.com/file/8x675fkdqfr6els/ctov-frequency-config-1.20.zip/file
