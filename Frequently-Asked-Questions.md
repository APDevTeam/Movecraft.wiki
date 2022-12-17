# Version support
| Minecraft Version (NMS revision) | Movecraft Version | Support Stage |
| ------------- | ------------- | ------------- |
| 1.19.3 (v1_19_R2) | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)** | Unsupported |
| 1.19.2 (v1_19_R1) | [Latest Alpha Release](https://github.com/APDevTeam/Movecraft/releases)* | Experimental |
| 1.18.2 (v1_18_R2) | [Latest Alpha Release](https://github.com/APDevTeam/Movecraft/releases)* | Experimental |
| 1.17.1 (v1_17_R1) | [Latest Alpha Release](https://github.com/APDevTeam/Movecraft/releases)* | Experimental |
| 1.16.5 (v1_16_R3) | [Latest Alpha Release](https://github.com/APDevTeam/Movecraft/releases) | Active Development |
| 1.15.2 (v1_15_R1) | [8.0.0-a.6](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0-a.6) | Unsupported |
| 1.14.4 (v1_14_R1) | [Latest Alpha Release](https://github.com/APDevTeam/Movecraft/releases) | Maintenance |
| 1.13.x | Unsupported due to Spigot API limitations (tags) | Unsupported |
| 1.12.2 (v1_12_R1) | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | Maintenance |
| 1.11.2 (v1_11_R1) | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | Maintenance |
| 1.10.2 (v1_10_R1) | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | Maintenance |
| 1.9.x | [5.0.0](https://dev.bukkit.org/projects/movecraft/files/944762) | Unsupported |
| 1.8.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/882670) | Unsupported |
| 1.7.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/873655) | Unsupported |
| 1.6.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/873655) | Unsupported |
| 1.5.x | [3.1.26](https://dev.bukkit.org/projects/movecraft/files/699667) | Unsupported |
| 1.2.5 | [8.6](https://dev.bukkit.org/projects/movecraft/files/594064) | Unsupported |
| 1.0.0 | [0.7.3](https://dev.bukkit.org/projects/movecraft/files/553267) | Unsupported |


*As always with Experimental Support, these are not to be used on a production server or anything you care about.

**As always with Dev Builds, expect no support or missing functionality.


# 8.0.0 Alphas won't load!
If the error is an `UnsupportedClassVersionError`, verify that you have installed Java 13+ and are using it for running your server.

If there is an error loading craft types stating that there is no valid tag, verify that the `file/movecraft-data.zip` datapack is loaded and enabled by running `/datapack list`.  If the datapack does not show up, stop the server, set `GeneratedDatapack: false` in the `plugins/Movecraft/config.yml` file, and restart the server.  Sometimes it takes a few times to get the datapack to load due to limitations in the Spigot API.



# What tags are available?
Vanilla Minecraft has a number of block tags by default, you can find them listed [here](https://minecraft.fandom.com/wiki/Tag#Blocks).
In addition, Movecraft adds its own datapack with some more tags, you can find them listed [here](https://github.com/APDevTeam/Movecraft/tree/main/modules/datapack/src/main/resources/movecraft-data/data/minecraft/tags/blocks).



# Direct control mode
The direct control mode has changed in v6. Now it only affects cruising: if you select the 4th slot in the hotbar it banks left, if you select the 6th slot it banks right.

