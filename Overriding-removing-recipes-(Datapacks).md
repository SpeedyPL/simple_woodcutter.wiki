# Overriding / Removing Recipes (Datapacks)

Simple Woodcutter allows datapacks to override existing recipes. This means you can change or replace any recipe added by the mod without editing the mod itself.

This system uses Minecraft’s built-in datapack priority system.

---

## 📁 Where to place files

Your datapack structure must look like this:

```plaintext id="d7q1pa"
data/
 └── simple_woodcutter/
     └── recipes/
         └── existing_recipe.json
```

### ⚠️ Important

To override a recipe, you must use:

* the **same file name**
* the **same namespace as the mod** (`simple_woodcutter`)

---

## 🔄 How override works

If the mod defines a recipe like:

```json id="k3l9xz"
{
  "type": "simple_woodcutter:woodcutting",
  "count": 5,
  "ingredient": {
    "item": "minecraft:acacia_boat"
  },
  "result": "minecraft:acacia_planks"
}
```

You can override it by creating a datapack file with the **same ID path**:

```plaintext id="p0w8cm"
data/simple_woodcutter/recipes/acacia_planks_from_acacia_boat_woodcutting.json
```

Minecraft will automatically replace the original recipe.

---

## ✏️ Example override

### Original behavior:

Acacia boat → 5 acacia planks

### Custom datapack override:

```json id="v2m7qd"
{
  "type": "simple_woodcutter:woodcutting",
  "count": 20,
  "ingredient": {
    "item": "minecraft:acacia_boat"
  },
  "result": "minecraft:stick"
}
```

Now acacia boats will produce sticks instead of planks.

---

## 🧪 How to test

1. Place datapack in your world:

```plaintext id="t9x2na"
world/datapacks/your_pack/
```

2. Run:

```mcfunction id="r4k1zz"
/reload
```

3. Open the Woodcutter GUI and check changes

---

## 💡 Tips

* You can fully rebalance the mod using datapacks
* Always test changes with `/reload`
