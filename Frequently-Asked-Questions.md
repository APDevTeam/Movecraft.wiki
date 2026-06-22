# Version support
Our version support policy is to support the latest version and the preceding "Major Update", and maintain all "Game Drops" in-between. If there is a hotfix for a game drop, we will remove support for the initial game drop and only support the hotfix version. If a breaking issue arises with an in-between version, we will likely drop support rather than fix it. This revised support policy better reflects the realities of Mojang's and Server Owner's update schedules.
| Minecraft Version | Movecraft Version | Support Stage |
| ------------- | ------------- | ------------- |
| 26.2 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :white_check_mark: Active Development |
| 26.1.2 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :yellow_square: Maintenance |
| 1.21.11 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :green_square: Full Support |
| 1.21.10 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :yellow_square: Maintenance |
| 1.21.8 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :yellow_square: Maintenance |
| 1.21.5 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :yellow_square: Maintenance |
| 1.21.4 | [Latest Beta Release](https://github.com/APDevTeam/Movecraft/releases) | :yellow_square: Maintenance |
| 1.21.3 | - | :x: Not supported |
| 1.21.1 | [Latest Dev Builds](https://github.com/APDevTeam/Movecraft/actions)* | :yellow_square: Maintenance |
| 1.20.6 | [Latest Beta Release](https://github.com/APDevTeam/Movecraft/releases) | :green_square: Full Support |
| 1.20.4 | - | :x: Not supported |
| 1.19.4 | [8.0.0 Beta 3](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0_beta-3) | :red_square: No longer supported |
| 1.18.2 | [8.0.0 Beta 5](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0_beta-5) | :red_square: No longer supported |
| 1.17.1 | [8.0.0 Beta 1](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0_beta-1) | :red_square: No longer supported |
| 1.16.5 | [8.0.0 Beta 2](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0_beta-2) | :red_square: No longer supported |
| 1.15.2 | [8.0.0 Alpha 6](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0-a.6) | :red_square: No longer supported |
| 1.14.4 | [8.0.0 Beta 1](https://github.com/APDevTeam/Movecraft/releases/tag/8.0.0_beta-1) | :red_square: No longer supported |
| 1.12.2 | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | :red_square: No longer supported |
| 1.11.2 | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | :red_square: No longer supported |
| 1.10.2 | [7.0.0](https://github.com/APDevTeam/Movecraft/releases/tag/7.0.0) | :red_square: No longer supported |
| 1.9.x | [5.0.0](https://dev.bukkit.org/projects/movecraft/files/944762) | :red_square: No longer supported |
| 1.8.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/882670) | :red_square: No longer supported |
| 1.7.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/873655) | :red_square: No longer supported |
| 1.6.x | [4.0.1](https://dev.bukkit.org/projects/movecraft/files/873655) | :red_square: No longer supported |
| 1.5.x | [3.1.26](https://dev.bukkit.org/projects/movecraft/files/699667) | :red_square: No longer supported |
| 1.2.5 | [0.8.6](https://dev.bukkit.org/projects/movecraft/files/594064) | :red_square: No longer supported |
| 1.0.0 | [0.7.3](https://dev.bukkit.org/projects/movecraft/files/553267) | :red_square: No longer supported |

*As always with Dev Builds, these are not to be used on a production server or anything you care about.

# Movecraft 8 (or it's addons) won't load!
If there is an error loading craft types stating that there is no valid tag, verify that the `file/movecraft-data.zip` datapack is loaded and enabled by running `/datapack list`.
- If the datapack does not show up, restart the server and Movecraft should automatically save it.  Sometimes it takes a few times to get the datapack to load due to limitations in the Paper API.
- If the datapack does show up but the error persists, delete it and let Movecraft regenerate it.  Mojang probably changed the datapack format.

# What tags are available?
Vanilla Minecraft has a number of block tags by default, you can find them listed [here](https://minecraft.wiki/w/Tag#Blocks).
In addition, Movecraft adds its own datapack with some more tags, you can find them listed [here](https://github.com/APDevTeam/Movecraft/tree/main/datapack/src/main/resources/movecraft-data/data/minecraft/tags/block).
