### Recomendation:
Higlhly recommended to use one of the following items and noting else:
* STICK - for generic items
* APLLE - for any eatable food
* WATER_BOTTLE - for any drinkable food
* ELYTRA - for any elytra

For Weapons and Armor you can use any armor and weapon you want, but don't forget that if you,for exmaple,using attribute GENERIC_ATTACK_SPEED, it'll be different for NETHERITE_SWORD and WOODEN_SWORD. Maybe, you'll have to put negative value.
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

### To create item textures you'll need:
1.Choose item you want to replicate, for example stick. In minecraft.models.item put stick.json and write some stuff as in example.

2.Go to your_namespace.models.item.model_path, shoose your_item.json and wirte some stuff as in example. You can find what "parent" mean in official documentation. Also here you should put your path to textures with namespace.

3.Put your textures in your_namespace.textures.item.path_to_texture. If you want to create animated item, mysterious_amulet.png.mcmeta can help you with that
