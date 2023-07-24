## Commands

`avlreload`

## Permissions

  `avl.disable`:
    description: Allows disabling AVL for users or worlds
    default: false

  `avl.reload`:
    description: Allows user to reload the config
    default: op

  `avl.restockcooldown.bypass`:
    description: Allows the player to bypass the restock on renaming villagers
    default: false

  `avl.renamecooldown.bypass`:
    description: Allows the player to bypass the cooldown on renaming villagers
    default: false

  `avl.togglecooldown.bypass`:
    description: Allows the player to bypass the cooldown on toggling villager ai
    default: false

  `avl.message.nextrestock`:
    description: Tells the player when the villager is restocking next
    default: true

  `avl.optimize`:
    description: Lets you disable villagers is a radius
    default: op



## How it works

Rename any villager to the name in the config which the default name is optimize. This will disable the villagers ai and will allow the plugin to restock it. Nametags are not used when naming villagers due to potentially discouraging players from "optimizing" them if they have to spend so many nametags. 

To disable the "optimization" of the villager rename it to anything else :D