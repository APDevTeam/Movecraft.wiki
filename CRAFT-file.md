The CRAFT-files are files that define a craft type. the format is .craft and are located in types folder on Movecraft.

# Mandatory flags
## name:
Description: Defines the name of the craft
Variable type: String
## maxSize:
Destription: Determines maximum size of the craft
Value type: Integer
## minSize:
Description: Determines minimum size of the craft
Value type: Integer
## allowedBlocks:
Description: Determines which blocks are allowed on craft
Value type: Array
## forbiddenBlocks
Description: Determines which blocks are forbidden on crafts
Value type: Array
## maxHeightLimit:
Description: Determines the max Y the upper boundary of a craft are allowed to go.
Value type: Integer
## speed:
Description: determines craft speed
Value type: Float
## sinkPercent:
Description: Determines required flyblock damage to sink a craft. Values can only be between 0.0 and 100.0.
Value type: Float

# Optional flags
## canCruise:
Description: Determines if a craft can cruise.
Value type: Boolean
Default value: false
## canFly:
Description: Determins if a craft is blocked by water
Value type: Boolean
Default value: true
## 

