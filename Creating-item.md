
***
Every item has default parameters you can't skip:

* display_name: String
* lore: list
* permission:String
* enabled: boolean
* texture_path: String
* material: String
* CustomModelData: int
In addition you can have 

`  pattern:`

    `- 'GGG'`

    `- 'GXG'`

    `- 'GGG'`

  `ingridients:`

    `G: GOLD_NUGGET`

  `amount: 1`

This is default parameters for every item.
In addition, you can create custom recipe for every item. It should be located under pattern. 
Item also should have ingridients: section. 
amount: is optional, if you want to have custom amount after crafting.
item can have attributes section. It supports all attributes from default game, should have at least name:. amount and equipment_slot have default values of 100 and HAND. 
attributes: [attributes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html)
equipement_slot: [equipement_slot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/EquipmentSlot.html)
You can assign interact event to an item by placing interact:
It should have [action](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/Action.html). 
Under action you can append play_particle,play_sound,execute_commands, where as_console: is optional,increment_durability,decrement_durability,remove_potion_effect,potion_effect.
Item can have enchantements by placing enchantements:. This enchantements are not from spigot. You should have efficiency, for example