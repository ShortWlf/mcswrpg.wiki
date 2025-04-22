##   Swrpgccrafting

**Swrpgccrafting** is a Minecraft mod that auto-generates a datapack from a configuration file. This datapack includes the `pack.mcmeta` file and recipe definitions.

###   Functionality

The mod performs the following actions upon initialization:

1.  Loads or creates a configuration file (`config/swrpgccrafting.json`).
2.  For each recipe defined in the configuration and for each datapack preset specified for that recipe:
    * Writes or updates the corresponding recipe file.
3.  Scans the datapack folder and removes any recipe files that are not present in the current configuration.
4.  Writes the `pack.mcmeta` file.

###   Configuration

The configuration file defines the following:

* Datapack metadata (`pack_mcmeta`).
* A list of recipes, including their crafting layout.
* A mapping of datapack presets, which define the folder structure for the datapack.

###   File Locations

* Datapack base folder: `world/datapacks/swrpgcrafting`
* Configuration file: `config/swrpgccrafting.json`