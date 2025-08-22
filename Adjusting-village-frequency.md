There are two methods for this.
## 1. Additional configs mods
From 1.19+, Sparse Structures mod [[Download]](https://modrinth.com/mod/sparsestructures) can be used for setting village frequency. Noted that CTOV and vanilla villages will be affected by your config.
## 2. The Datapack Method
How to use this datapack:

Download this and edit data/minecraft/worldgen/structure_set/village.json or pillager.json
Do not changes anything in "structure"
Scroll down to the bottom of the file edit only these values
The numbers here are in chunks.
"spacing" is the maximum distance between two structure in the set
"separation" is the minimum distance between two structure in the set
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
