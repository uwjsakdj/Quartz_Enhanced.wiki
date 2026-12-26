# 📜 Changelog

Here you can find all the important updates and changes for Quartz Enhanced.

---
## [2.1.0]
### Additions
* **Blaze Quartz Armor**: While worn, sets enemies that attack you in melee on fire and grants immunity to fire-type damage. Wearing the full set allows you to walk on lava.

---
## [2.0.0]
### Additions
* **Blaze Quartz Sword**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire. Rapidly hitting 4 times in a row causes the 4th hit to deal fire damage to all creatures within 3 blocks in front of the player.
* **Blaze Quartz Axe**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire. Right-click to switch between Normal and Charcoal modes. In Charcoal mode, mining logs drops charcoal.
* **Blaze Quartz Pickaxe**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire. Mining ores directly drops the smelted result (the product obtained by smelting the ore in a furnace).
* **Blaze Quartz Shovel**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire. Sneak + right-click on grass or flowers clears all grass and flowers within a 5×5×3 area. This does not clear saplings, crops, or berry bushes. Each cleared grass/flower has a 50% chance to drop 1 **Roasted Seeds**.
* **Blaze Quartz Hoe**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire.
* **Blaze Quartz Knife**: Attacks set targets on fire for 5 seconds. It will not be destroyed when thrown into fire. Cutting raw meat on a cutting board with this item drops the cooked product (e.g., cutting raw chicken yields **Cooked Chicken Cuts** and **Bone Meal**).
* **Roasted Seeds**: Each grass/flower cleared by the **Blaze Quartz Shovel** has a 50% chance to drop 1 **Roasted Seeds**. Eating it restores 1 hunger point.

### Changes
* **Leaf Phasing**: While under the **Leaf Phasing** effect, you no longer take damage from berry bushes, and your movement speed while passing through leaves is 0.85× normal.

### Known Issues
* **Blaze Quartz Knife Cutting Board Sound**: When using the **Blaze Quartz Knife** to cut items on a cutting board, the sound played differs from the sound played when using a normal knife.

### ⚠️ Notice
* Starting from version 2.0.0, this mod will no longer maintain the following language files: `ja_jp`, `ko_kr`, `ru_ru`, `zh_hk`, and `zh_tw`. Future translation work will be handled by the community. To submit translations, please create an Issue or Pull Request on the GitHub repository.

---
## [1.9.3Beta]
### Additions
* **Blaze Quartz Ingot**, **Blaze Quartz Nugget**, and **Blaze Quartz Block**: Added these new items in preparation for the upcoming equipment tier.

### Changes
* **Moonlight Blade Day/Night Detection**: Fixed the day/night detection logic for the **Moonlight Blade** in non-vanilla dimensions (e.g., The Aether).
* **Moonlight Blade Skill Damage**: Reduced from 50% to 25% of the target's current (remaining) health (no longer based on max health).
* **Moonlight Blade Skill Night Multiplier**: The skill damage is no longer affected by night environment multipliers.

---
## [1.9.2Beta]
### Additions
* **Blaze Resonance Stone**: Added, as preparation for the next stage of content.
* **Custom Death Messages**: Added two new custom death messages for the **Prickly** effect and the **Resonance Workbench** explosion.

### Changes
* **Resonance Workbench Explosion Damage**: Reduced the damage caused by the **Resonance Workbench** explosion.
* **Enchanted Golden Apple Recipe Safety Value**: Lowered the safety value for crafting **Enchanted Golden Apples** in the **Resonance Workbench**, making them rarer.

---
## [1.9.1Beta]
### Additions
* **New Effect - Leaf Phasing**: When active, you can pass through leaves and waterlogged leaves as if they were air. This is compatible with all blocks under the `minecraft:leaves` tag, as well as Mangrove Roots.
* **Leaf Phasing Potion**: Can be brewed using a Nature Resonance Stone.

### ⚠️ Notice
* To implement the "Leaf Phasing" effect, **Mixin injection** has been introduced into this mod. Please be aware that this increases the risk of game instability or crashes. If you encounter any errors related to this mod, please report the issue on our [GitHub page](https://github.com/uwjsakdj/Quartz_Enhanced/issues).

---
## [1.9.0]
### Additions
* **Prickly Effect**: Added all potions and tipped arrows related to the **Prickly** effect.

---
## [1.8.0]
### Additions
* **New Advancements**: Added two new advancements, unlocked upon obtaining the **Chaos Blade** and the **Moonlight Blade** respectively.

### Changes
* **Missing Translations**: Completed all missing translations.

### ⚠️ Notice
* **Version Naming Notice**: The "Beta" in the jar version number was an accidental input; this version is a stable release.

---
## [1.7.2Beta]
### Additions
* **Moonlight Blade**: A new Epic weapon. Deals 7 attack damage with an attack speed equal to the **Chaos Blade**. Requires 2x experience for Mending repairs and has no traditional repair material. Grants a 10% increase to attack speed and damage at night, an additional 10% during a full moon, and a 5% increase during rainy nights in the Overworld. Has no effect in the Nether, but permanently provides the full moon bonus in the End. Provides Night Vision while held at night in the Overworld or in the End. Hold right-click for 2 seconds to lock onto a mob. Upon release, deals 50% of the target's max health + 5 damage after 3 seconds, applying Slowness III (20s) and Weakness III (30s). Cannot be used during the day or in the Nether. Has a 15-second cooldown. Generates in End City loot chests with a 2.3% chance.

---
## [1.7.1Beta]
### Additions
* **Chaos Blade**: A new Epic weapon. Attacks spawn dark/purple particles and have a high chance to apply random positive/negative effects to both the target and the wielder. Holding right-click for 2 seconds randomly fires a Wither Skull, Dragon Fireball, or Warden Sonic Boom (20s cooldown).
* **Chaos Blade Passives**: Grants immunity to Wither and Darkness effects, immunity to Dragon Breath damage (including your own fireballs), and 50% resistance to Warden Sonic Boom damage while held.
* **Chaos Blade Special Mechanics**: Rarely found in Ancient City and End City loot chests. Can only be repaired by 100 durability per Nether Star in an anvil. Consumes 3x experience when using Mending repairs.

### Changes
* **Update Checker Log Output Toggle**: Added a log output toggle for the update checker to avoid console spam when offline.

---
## [1.7.0]
### Changes
* **Quartz Splinter Rarity**: Adjusted the rarity of **Quartz Splinter** to Rare.
* **Missing Translations**: Completed missing translations.

---
## [1.6.1Beta]
### Additions
* **Config Screen**: Added a config screen to the Forge Mod List. Players can now check for updates, adjust configurations via a visual GUI, and access a direct button to report issues.
* **Create Recipe Toggles**: Added toggles for Create's Millstone and Crushing Wheel quartz recipes. This prevents recipe conflicts with other mods (e.g., the "Create: Crushing Quartz" mod).

---
## [1.6.0]
### Additions
* **Quartz Splinter**: Obtained with a chance when grinding quartz on obsidian.
* **Quartz Splinter Bread**: Crafted from a **Quartz Splinter** and Bread. Grants **Prickly I** for 1 minute when consumed.
* **Reinforced Quartz Equipment & Nature Quartz Equipment**: Can now be trimmed at the Smithing Table.

### Changes
* **Missing Translations**: Completed missing translations.

---
## [1.5.4Beta]
### Changes
* **Code Optimization**: Optimized code.
* **Quartz Grinding**: Changed the method of grinding quartz into quartz powder from single right-clicking to holding right-click.

### Fixes
* **Resonance Workbench Output Slot**: Fixed the misalignment issue of the **Resonance Workbench's** output slot (including the output slot displayed in JEI) and redrawn the GUI.

---
## [1.5.3Beta]
### Additions
* **Prickly**: A new effect that currently has no acquisition method. When hit by a melee attack, it reflects thorns damage back to the attacker. Higher levels increase the reflection multiplier.
* **Resonance Crafting Recipes**: Added four new resonance crafting recipes.

### Changes
* **Nature Quartz Axe**: Changed the effect from granting Haste after mining 50 blocks to a 1% chance to gain Haste II for 15 seconds on each block mined.
* **Nature Quartz Pickaxe**: Adjusted the experience gained from mining blocks from 1-9 to 1-3.

### Fixes
* **Nature Quartz Shovel**: Fixed an issue where right-clicking Aether Dirt, Aether Grass Block, and Enchanted Aether Grass Block from The Aether mod to convert them into Aether Dirt Paths would consume durability. (It no longer consumes durability.)
* **Nature Quartz Axe**: Stripping logs no longer consumes durability, and the chance for double log drops when mining now triggers correctly.

---
## [1.5.2Beta]
### Additions
* **Resonance Recipes**: Added 5 new resonance recipes. You can now even craft the extremely rare **Enchanted Golden Apple** using the **Resonance Workbench**.

### Fixes
* **Resonance Workbench UI Tooltips**: Fixed an issue where item tooltips were not rendering when hovering the mouse over items in the **Resonance Workbench** UI.

---
## [1.5.1Beta]
### Additions
* **Quartz Laboratory**: A new structure that generates underground.

### Changes
* **Safety Value Mechanic**: Added a **Safety Value** mechanic to the **Resonance Workbench**. This safety value is now displayed on JEI recipes. If the safety value is less than 100%, the crafting process may explode.

### Fixes
* **JEI "+" Button Transfer**: Fixed an issue where the JEI "+" button transfer would misplace items. Recipes can now be correctly placed into the corresponding slots when transferring items to the **Resonance Workbench**.

---
## [1.5.0a]
### Fixes
* **Nature Quartz Hoe**: The **Nature Quartz Hoe** now correctly makes farmland moist when tilling (as long as the modded farmland uses the standard `moisture` property).

---
## [1.5.0]
### Additions
* **Nature Quartz Armor Set**: Added the full **Nature Quartz Armor** set. Wearing the full set grants **+20 Max Health**. When taking damage, there is a 5% chance to gain **Resistance II** for 30 seconds. When health drops below 10, grants **Regeneration III** for 15 seconds. Wearing any single piece grants immunity to sweet berry bush damage and Wither damage.
* **New Advancement - Come to Life**: Added a new advancement "**Come to Life**", unlocked by obtaining any piece of the **Nature Quartz Armor**.

### Changes
* **Translations**: Synchronized translations across all language files.

---
## [1.4.5Beta]
### Additions
* **Reinforced Quartz Knife**: +4 max health while held. 100% chance to double mob drops on kill. 1% chance to gain **Strength II** for 10 seconds on each hit. Compatible with Farmer's Delight mechanics.
* **Tool Crafting Recipes**: Added crafting recipes for the tools introduced in the previous version.

---
## [1.4.4Beta]
### Additions
* **Nature Quartz Axe**: +8 max health while held. Stripping logs no longer consumes durability. Mining any log has a 15% chance to drop an extra log of the same type (yes, this can be used to farm logs). Every 50 logs mined grants the player **Haste II** for 15 seconds.
* **Nature Quartz Pickaxe**: +8 max health while held. Mining a block grants 1~9 experience points at random, and each block mined has a 1% chance to grant **Haste II** for 15 seconds.
* **Nature Quartz Shovel**: +8 max health while held. Converting blocks into dirt paths no longer consumes durability (may not work correctly with some mods). Each block mined has a 1% chance to grant **Haste II** for 15 seconds.
* **Nature Quartz Hoe**: +8 max health while held. Tilling soil now produces moist farmland (may not work correctly with some mods).

### Changes
* **Open Source**: The full source code of this mod is now open-sourced on GitHub.

---
## [1.4.3Beta]
### Additions
* **Quartz Powder**: Obtained by grinding — hold quartz and right-click on obsidian. More features will be added in the future. If you have the Create mod installed alongside this mod, you can also obtain **Quartz Powder** via Crushing Wheels or a Millstone. Additionally, **Quartz Powder** can be pressed back into Quartz.
* **Resonance Workbench**: This new workstation block was created to better accommodate the **Resonance Stone** added in previous updates. JEI support has been added to view the craftable recipes for the **Resonance Workbench**. It can be used to craft **Resonance Stone**, **Nature Resonance Stone**, and **Nature Quartz Ingot**. As a result, the crafting recipes for **Resonance Stone**, **Nature Resonance Stone**, and **Nature Quartz Ingot** in the vanilla crafting table have been removed.

---
## [1.4.2Beta]
### Additions
* **Reinforced Quartz Knife**: Added the **Reinforced Quartz Knife**, craftable with **Reinforced Quartz Ingot**. It shares identical functionality with the knives from **Farmer's Delight**. Note that **Farmer's Delight** is required to access all its Farmer's Delight-related features.

### Changes
* **High-Damage Bonus Durability Threshold**: Changed the durability threshold for the high-damage bonus on **Reinforced Quartz**-crafted weapons and tools from 1 point to 10 points.

---
## [1.4.1Beta]
### Additions
* **Nature Quartz Ingot**, **Nature Quartz Sword**, and **Resonance Stone**: Added these items, paving the way for the next update phase.
* **Nature Quartz Tools**: Tools crafted from **Nature Quartz Ingots** increase your maximum health while held. When your health is low, you gain Regeneration while holding **Nature Quartz Tools**, and enemies you attack will be inflicted with the Wither effect.

### Fixes
* **Reinforced Quartz Tools (Sharpness/Smite/Bane of Arthropods)**: For **Reinforced Quartz** tools enchanted with Sharpness, Smite, or Bane of Arthropods, the bonus damage at 1 remaining durability now properly scales with enchantment bonuses. Final damage calculation: (base damage + enchantment damage) × 3.
* **Reinforced Quartz Sword Base Damage**: Adjusted the base damage of the **Reinforced Quartz Sword** to 8 attack points.

### Compatibility
* **Botania Mana Pool Conversion**: **Reinforced Quartz Ingots** can now be converted into **Nature Quartz Ingots** via Botania's Mana Pool.

---
## [1.4.0]
### Additions
* **Reinforced Quartz Block**: Added the **Reinforced Quartz Block**. Its current texture is still unpolished.
* **Reinforced Quartz Armor Set**: Added the **Reinforced Quartz Armor** set. Its defense values are temporarily on par with Netherite Armor and will be rebalanced in future updates.

---
## [1.3.0]
### Additions
* **Quartz Nether Fungus Aromatic Stew** and **Quartz Honey Pudding**: Added new foods, with crafting compatibility for **Farmer's Delight**.
* **Quartz Jade Magic Wand**: Added a new powerful weapon.
* **Item Descriptions**: Added descriptions for some items, visible when hovering over them in the inventory.

---
## [1.2.1Beta]
### Changes
* **Quartz Refreshing Sweet Soup** and **Quartz Nether Fungus Aromatic Stew**: Can now be cooked in the Cooking Pot from **Farmer's Delight**.

---
## [1.2.0b]
### Additions
* **New Localizations**: Added `zh_tw`, `zh_hk`, `ja_jp`, `ko_kr`, and `ru_ru`.

### Fixes
* **Tool Durability**: Fixed some tools incorrectly having a durability value of 899 instead of 1796.

---
## [1.2.0]
### Additions
* **Reinforced Quartz Tools**: Added **Reinforced Quartz Tools**, crafted from **Reinforced Quartz Ingots** — a solid alternative to Netherite tools.
* **Fine Quartz Jade**: Added **Fine Quartz Jade**. Smelt **Quartz Jade** in a Blast Furnace for 1 minute to obtain it, and you will gain 1 experience point per smelt.
* **Quartz Refreshing Sweet Soup**: Added the **Quartz Refreshing Sweet Soup**, a refreshing bowl-served beverage. It can be crafted with Sugar, Nether Quartz, a Water Bottle, and a Bowl.
* **Quartz Refreshing Sweet Soup Effects**: Consuming the **Quartz Refreshing Sweet Soup** restores hunger and saturation, and grants the **Speed** and **Haste** status effects.
* **New Advancement - Refreshing Nectar**: Added 1 new advancement: **Refreshing Nectar**.

### Changes
* **Stellar Jade Removal**: Removed **Stellar Jade** from the previous version as it had no practical use. It has been replaced with **Quartz Jade**.
* **Signature Mechanic (Unchanged)**: The core mechanic remains unchanged: when a **Reinforced Quartz Tool** is down to its last durability point, its fractured quartz surface deals increased damage.

---
## [1.1.0]
### Additions
* **Enhanced Quartz Ingot**: Added **Enhanced Quartz Ingot**, smelted from **Unsmelted Quartz Mixture** in a blast furnace.
* **Enhanced Quartz Sword**: You can now craft an **Enhanced Quartz Sword** using **Enhanced Quartz Ingots**, serving as a great alternative to Netherite Swords.
* **Quartz Apple**: **Quartz Apples** can be crafted from Quartz and Apples, though they don't seem very tasty.
* **Star Jade**: Added **Star Jade** from the game "Honkai: Star Rail," but it cannot be used for Warps.
* **Advancements & Challenge**: Added 2 advancements and 1 challenge.

### Changes
* **Enhanced Quartz Sword Signature Mechanic**: When the **Enhanced Quartz Sword** is about to break, its shattered quartz surface deals increased damage.

---
## [1.0.2Beta]
### Additions
* **New Weapon**: Added a new weapon crafted from **Reinforced Quartz Ingots**.

### ⚠️ Notice
* The final official version may change the data of existing items.

---
## [1.0.1Beta]
### Additions
* **Quartz Apple**: Added a test food, **Quartz Apple**. It can be crafted in a way similar to crafting a **Golden Apple**.

### ⚠️ Notice
* **Known Issue**: The Chinese description of the mod in the game may appear as garbled text.

---
## [1.0.0Beta]
### Additions
* **Reinforced Quartz Ingot** and **Unsmelted Quartz Mixture**: Added.

### ⚠️ Notice
* **Test Update**: This update is only for testing synthesis recipes; please wait for detailed content in future versions.

---