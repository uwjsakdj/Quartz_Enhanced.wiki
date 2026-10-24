# Custom Resonance Recipes

The Resonance Workbench supports adding new crafting recipes via Datapacks. All recipe files must be placed in the `data/<your_namespace>/recipes/resonance/` directory.

## Basic Recipe Template

```json
{
  "type": "quartz_enhanced:resonance",
  "resonance": {
    "item": "minecraft:nether_star"
  },
  "ingredients": [
    { "item": "minecraft:quartz" },
    { "item": "minecraft:quartz" },
    { "item": "minecraft:quartz" },
    { "item": "minecraft:quartz" }
  ],
  "output": {
    "item": "quartz_enhanced:quartz_jade",
    "count": 1
  },
  "time": 300,
  "safety": 1000
}
```
| Field | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | String | Yes | Must be `"quartz_enhanced:resonance"` |
| `resonance` | Object | Yes | The item required in the center resonance slot. Supports `item` or `tag`. |
| `ingredients` | Array | Yes | An array of exactly 4 items for the four waiting slots. **Matching is order-independent**. |
| `output` | Object | Yes | The output result. Format: `{"item": "item_id", "count": amount}` |
| `time` | Integer | No | Crafting time in ticks (20 ticks = 1 second). Default is `200` (10 seconds). |
| `safety` | Integer | No | Safety value from `0` to `1000`. Default is `1000` (100% safe). If lower than 1000, there is a chance the workbench will explode at 50% progress. |

## Advanced Example (Using Tags)
You can use a tag instead of an item to accept any item that belongs to a specific tag (e.g., any type of quartz dust).
```json
{
  "type": "quartz_enhanced:resonance",
  "resonance": {
    "item": "minecraft:diamond"
  },
  "ingredients": [
    { "item": "minecraft:quartz" },
    { "item": "minecraft:amethyst_shard" },
    { "tag": "forge:dusts/quartz" },
    { "item": "minecraft:quartz" }
  ],
  "output": {
    "item": "quartz_enhanced:resonance_stone",
    "count": 2
  },
  "time": 600,
  "safety": 500
}
```
_(This recipe takes 30 seconds and has a 50% chance of exploding!)_