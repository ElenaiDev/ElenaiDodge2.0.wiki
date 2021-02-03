# The Mod Config and you!

Elenai Dodge 2 features a pretty hefty Mod Config, however it's full of in-game information to get you started!

Please note that for the 1.16.X versions of the mod, you will have to navigate to .minecraft/config/elenaidodge-client.toml and .minecraft/config/elenaidodge-common.toml in order to edit the default values!

### A note on Armor Weights
The armor weight system is designed to be intuitive and easy to use! All you need to do is add the item id of your modded item to the list with its weight value **in half feathers**. (E.g. an item that weighs six feathers actually has a weight of twelve).

* 1.12.2: Simply open the mod config, navigate to the armor weights section and press the '+' button, now type in your weight as such "modid:item=value". It's that easy! I plan to add default armor weights from other mods to the default list, but adding compatibility yourself is easy.
* 1.16.X+: Open your **common** Mod Configuration file as explained above and find the weights section! To add a new item, simply add ",modid:item=value". Please note the **comma** as this is a CSV String.