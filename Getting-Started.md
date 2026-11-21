# 🚀 Getting Started

Welcome to **Quartz Enhanced**! This mod expands the vanilla quartz into a whole new tier of progression, featuring unique equipment, custom crafting mechanics, and challenging goals.

## ✨ What are the Features?

Here is a quick overview of what this mod brings to your world:

### ⚔️ Unique Equipment & Tools
From the shattered strength of **Reinforced Quartz** to the life-infused **Nature Quartz**, this mod adds complete sets of armor, swords, pickaxes, axes, shovels, and even knives. Each tool comes with its own unique passive abilities and visual effects!

![quartz armor and weapons](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/quartz%20armor%20and%20weapons.png)
> *Note: The armor stand posing feature shown in the image is provided by another mod (Armor Poser) and is not part of Quartz Enhanced.*

### 🍲 Flavorful & Beneficial Foods
Discover a new culinary experience! Feast on foods like the **Quartz Honey Pudding**, **Refreshing Sweet Soup**, or the crunchy **Quartz Splinter Bread**. Each food item provides not only nutrition but also unique buffs to aid your survival.

![mod's custom food items](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/mod's%20custom%20food%20items.png)
> *Note: The background blocks in the image (stove, cutting board, cooking pot, skillet, cabinets, etc.) are from the another mod (Kaleidoscope cookery &Farmer's Delight) and are not part of Quartz Enhanced.*

### 🏆 Exciting Advancements

Track your progress and challenge yourself with a brand-new advancement tree. From crafting your first Quartz Ingot to wielding the legendary **Chaos Blade**, every milestone is recognized.

![mod's advancement tab](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/mod's%20advancement%20tab.png)
---
## 🧭 How to Start Your Journey

Every legendary adventure begins with a single step. Your journey in Quartz Enhanced can be broken down into three major stages:

### 🔨 Stage 1: The Spark of Reinforced Quartz
Everything begins with just **5 Nether Quartz** and **4 Diamonds**. With these simple materials, you can forge your first set of **Reinforced Quartz** weapons and armor. This newfound power will help you survive the harsher environments of the world and serve as the foundation for what's to come.

![recipe_Reinforced_Quartz](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/recipe_Reinforced_Quartz.png)

![player_holding_Reinforced_Quartz_gear.png](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/player_holding_Reinforced_Quartz_gear.png)

### 🪄 Stage 2: Resonance & Nature's Power
As you progress, you must craft a **Resonance Workbench**. By using this advanced workstation to perfectly resonate **Reinforced Quartz Ingots** with a **Nature Resonance Stone**, you can unlock the secrets of life and craft the life-infused **Nature Quartz** equipment and tools. These tools boast unique passive abilities that will make you stronger than ever before.
![The_Resonance_Workbench_interface](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/The_Resonance_Workbench_interface.png)

### 🌍 Stage 3: Secrets of the World
With your powerful gear equipped, it is time to explore the mysterious world. Dig deep underground to discover the hidden **Quartz Laboratory**, rummage through the loot of **Ancient Cities** and **End Cities** in search of the legendary **Chaos Blade**, and ultimately unlock all the ancient secrets regarding quartz. Your final trials await!
![player_holding_the_Chaos_Blade](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/player_holding_the_Chaos_Blade.png)

---
## ⚙️ Configuration Guide (For Players)

We know not everyone likes digging through code files! That's why Quartz Enhanced provides a simple way to customize your experience.

There are **two ways** to change the mod's settings: the In-Game Interface (easiest) and the Config File (for advanced users).

### 🖥️ Method 1: The In-Game Interface (Recommended)

You can adjust almost all settings without ever leaving the game!

1. From the main menu, click **Mods**.
2. Find **Quartz Enhanced** in the list and click on it.
3. Click the **Config** button at the bottom.
4. Here, you can easily toggle buttons (ON/OFF) to change wand targets, type in the damage radius, and even check for mod updates!
![The_In-Game_Interface2](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/The_In-Game_Interface2.png)
---

### 📄 Method 2: Editing the Config File

If you are playing on a server or just prefer editing files, you can find the configuration file here:
`config/quartz_enhanced-common.toml`

Open this file with any text editor (like Notepad). Here is a simple guide on what each setting does:

#### 🪄 1. Quartz Jade Magic Wand Settings
These settings control who your magic wand will attack.

*   `wandAttackHostile = true`
    *(Default: true)* Should the wand attack hostile mobs like Zombies? 
*   `wandAttackNeutral = false`
    *(Default: false)* Should the wand attack neutral mobs like Endermen or Polar Bears? 
*   `wandAttackFriendly = false`
    *(Default: false)* Should the wand attack friendly mobs like Cows or Villagers? 
*   `wandAttackPlayers = false`
    *(Default: false)* Should the wand attack other players (excluding yourself)? 
*   `wandDamageRadius = 200`
    *(Default: 200)* How wide the wand's damage area is (in blocks). You can set this from 1 to 1000.

#### ⚙️ 2. Create Mod Integration Settings
If you have the **Create** mod installed, these settings let you turn off specific quartz recipes to avoid conflicts with other mods.

*   `enableCreateCrushing = true`
    *(Default: true)* Allows you to crush quartz into powder using Create's Crushing Wheels.
*   `enableCreateMilling = true`
    *(Default: true)* Allows you to mill quartz into powder using Create's Millstone.

> *⚠️ **Important Note for Recipe Changes:** If you change the Create recipe settings (turn them ON or OFF) in the config file, you **must** type `/reload` in the game chat (or restart the game) for the changes to actually take effect in JEI and the machines!*