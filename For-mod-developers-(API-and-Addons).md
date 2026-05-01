# API/Addons

Simple Woodcutter provides a lightweight API for adding custom woodcutting recipes and integrating with other mods.

This allows other mod developers to extend the system without modifying the base mod.

---

## 🔌 Adding recipes in code

You can register woodcutting recipes using the helper class:

```java id="api1"
Woodcutting.woodcutting(
    RecipeCategory.BUILDING_BLOCKS,
    consumer,
    Items.OAK_LOG,
    Items.OAK_PLANKS,
    4
);
```

---

## 📦 Using tags

To support modded wood or flexible inputs, use tags:

```java id="api2"
Woodcutting.woodcutting(
    RecipeCategory.BUILDING_BLOCKS,
    consumer,
    ItemTags.LOGS,
    Items.OAK_PLANKS,
    4
);
```

---

## 🧩 Mod compatibility example

Example usage for modded wood (e.g. Biomes O’ Plenty):

```java id="api3"
Woodcutting.woodcutting(
    RecipeCategory.BUILDING_BLOCKS,
    consumer,
    ModTags.FIR_LOGS,
    ModItems.FIR_PLANKS,
    4
);
```

---

## ⚙️ How it works

The API is built on top of Minecraft’s recipe system:

* Recipes are registered via `RecipeProvider`
* Uses `Ingredient` for input flexibility
* Outputs are standard `ItemStack`

---

## 📁 Dependency (for modders)

Add the Modrinth Maven repository:

```gradle (honestly? I have no idea why normal, short version doesn't work for my mod) id="api4"
repositories {
    exclusiveContent {
        forRepository {
            maven {
                url "https://cursemaven.com"
            }
        }
        filter {
            includeGroup "curse.maven"
        }
    }
}
```

Then include the mod:

__****Forge:****__
```gradle id="api5"
dependencies {
    implementation fg.deobf("curse.maven:simple-woodcutter-1530412:(file id)")
}
```

__****Fabric:****__
```gradle id="api5"
dependencies {
    modImplementation "curse.maven:simple-woodcutter-1530412:(file id)"
}
```

__file id: (you have to go to the "files" section and select a version you want to use)__


<img width="722" height="52" alt="image" src="https://github.com/user-attachments/assets/0fa99b9b-fd1d-4e30-b19f-c575ca174c92" />
