To create item textures you'll need to follow:
1.Choose your namespace. In our case it's empire_items and locate it under assets.
2.Create folderw [models,textures] in your namespace folder.
3.In assets you already have [models,textures,font,optfine,texts] folders
### font:
Can contain custom hud or emojis in default.json(not supported yet)
### textures.gui.title:
Contains menu loading screen
### texts:
contains splashes txt. it's the splashes in main menu.
### OPTFINE:
contains color.properties, which defines your loading screen background color. Current is #111114
### cit:
Contains ui, which is needed for main menu in game /menu. Here you can rename items, so you can see icons instead of DIAMOND, DIRT and etc.
### armor:
Here you can put custom textured item models. It already contains brief example of custom items.
### models.item:
It contains item, you want to replace by your new custom item.
Ite contains few examples.
### assets.your_namespace.models
Here you should provide your models from minecraft.models.item.item_name.json. Also contains examples.
### assets.your_namespace.textures.item
Here you should put you texture.png . Also contains animated items

