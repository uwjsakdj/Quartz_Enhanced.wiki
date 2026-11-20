# ⚙️ Mod Configuration Guide

Quartz Enhanced provides flexible configuration options to tailor the gameplay experience, especially for modpack developers. 

There are two ways to modify the configuration: the **In-Game Visual Interface** (recommended for players) and the **Configuration File** (recommended for server admins and modpack developers).

---

## 🖥️ 1. In-Game Visual Interface

You can easily adjust most settings directly inside the game without touching any files.

1. Go to the main menu and click **Mods**.
2. Find **Quartz Enhanced** in the list and select it.
3. Click the **Config** button at the bottom.

From this interface, you can:
*   **Mod Version**: Check for mod updates and access direct download links for CurseForge and Modrinth.
*   **Mod Settings**: Use visual toggles and input boxes to adjust wand targets, damage radius, and Create recipe toggles.
*   **Issue Report**: Quickly open the GitHub Issues page to report bugs or suggest features.

![In-Game Visual Interface](https://raw.githubusercontent.com/uwjsakdj/Quartz_Enhanced/master/images/wiki%20images/In-Game%20Visual%20Interface.png)

---

## 📄 2. Configuration File

If you are running a dedicated server or configuring a modpack, you can edit the `.toml` file.

**File Location:** `config/quartz_enhanced-common.toml`

### 🪄 Quartz Jade Magic Wand Settings

| Config Key | Default Value | Description |
| :--- | :--- | :--- |
| `wandAttackHostile` | `true` | Whether the wand attacks hostile mobs (Zombies, Skeletons, etc.). |
| `wandAttackNeutral` | `false` | Whether the wand attacks neutral mobs (Endermen, Zombified Piglins, Polar Bears, etc.). |
| `wandAttackFriendly` | `false` | Whether the wand attacks friendly mobs (Animals, Villagers, Aquatic mobs, etc.). |
| `wandAttackPlayers` | `false` | Whether the wand attacks other players (excluding the caster). |
| `wandDamageRadius` | `200` | The cylindrical radius (in blocks) of the wand's final damage. <br>*(Range: 1 ~ 1000)* |

### ⚙️ Create Mod Integration Settings

These options allow you to disable specific quartz processing recipes to prevent conflicts with other mods.

| Config Key | Default Value | Description |
| :--- | :--- | :--- |
| `enableCreateCrushing` | `true` | Whether to enable the Quartz Crushing recipe for Create's Crushing Wheels. |
| `enableCreateMilling` | `true` | Whether to enable the Quartz Milling recipe for Create's Millstone. |

---

## ⚠️ Important Notes

*   **Wand Settings**: Changes to the wand settings usually take effect immediately after saving, but some effects may only apply to newly cast spells.
*   **Recipe Toggles**: If you change `enableCreateCrushing` or `enableCreateMilling`, you **must execute the `/reload` command** in-game (or restart the game/server) for the recipe changes to take effect. The game needs to reload the datapack to add or remove the recipes from JEI and the machines.