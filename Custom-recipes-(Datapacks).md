# Datapack Recipes

Simple Woodcutter supports datapacks, allowing you to add your own woodcutting recipes without creating a mod.

---

## 📁 Folder Structure

Your datapack should look like this:

```
data/
 └── your_namespace/
     └── recipes/
         └── example_recipe.json
```

---

## 🔧 Basic Example

```
{
  "type": "simple_woodcutter:woodcutting",
  "count": 5,
  "ingredient": {
    "item": "minecraft:acacia_boat"
  },
  "result": "minecraft:acacia_planks"
}
```

---

## 📌 Fields

* **type** → must be `simple_woodcutter:woodcutting`
* **ingredient** → input item or tag
* **result** → output item
* **count** → output amount (optional, default = 1)

---

## 🧩 Using Tags

You can use tags instead of items:

```
{
  "type": "simple_woodcutter:woodcutting",
  "count": 4,
  "ingredient": {
    "tag": "minecraft:acacia_logs"
  },
  "result": "minecraft:acacia_planks"
}
```

This allows compatibility with modded wood.

---

## 🔥 Modded Example

```
{
  "type": "simple_woodcutter:woodcutting",
  "count": 4
  "ingredient": {
    "tag": "biomesoplenty:fir_logs"
  },
  "result": "biomesoplenty:fir_planks",
}
```

---

## 🧪 Testing Your Recipe

1. Place datapack in your world or server
2. Run `/reload`
3. Open the Woodcutter
4. Check if your recipe appears