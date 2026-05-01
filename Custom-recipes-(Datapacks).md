# Datapack Recipes

Simple Woodcutter supports datapacks, allowing you to add your own woodcutting recipes without creating a mod.

***

## Folder Structure

Your datapack should look like this:

data/
 └── your_namespace/
     └── recipes/
         └── example_recipe.json

***

## Basic Example

{
  "type": "simple_woodcutter:woodcutting",
  "ingredient": {
    "item": "minecraft:oak_log"
  },
  "result": "minecraft:oak_planks",
  "count": 4
}

***

## Fields

- type → must be `simple_woodcutter:woodcutting`
- ingredient → input item or tag
- result → output item
- count → output amount (optional, default = 1)

***

## Using Tags

You can use tags instead of items:

```md
{
  "type": "simple_woodcutter:woodcutting",
  "ingredient": {
    "tag": "minecraft:logs"
  },
  "result": "minecraft:oak_planks",
  "count": 4
}

***

## 🔥 5. Example for modded wood

```md
{
  "type": "simple_woodcutter:woodcutting",
  "ingredient": {
    "tag": "biomesoplenty:logs"
  },
  "result": "biomesoplenty:fir_planks",
  "count": 4
}