Name allows you to set a unique name to your craft. When a craft is named, it will appear in the contact message when another craft makes contact with it. It will also show up in /contacts with the name.

Named craft will have the first message show like: "name of craft (type of craft)" while unnamed crafts are shown like "type of craft" in the first message

# Naming a craft
To name a craft, you simply place a sign on it with Name: on the first line, then the name you wand to give on the second, third and/or fourth lines. 

# Restricting nameability of craft types
You can restrict the nameability of crafts by adding the `canBeNamed` craft flag to the .craft file and set it to false. This will prevent players from piloting unnameable crafts if a name sign is found on it

# Using permissions
To use permissions, `RequireNamePerm` must be set to true in config.yml. Then the following permissions must be assigned:
* `movecraft.name.use`: Permission to use the name feature
* `movecraft.name.place`: Permission to place Name signs