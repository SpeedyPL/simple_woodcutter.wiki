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

Add the Maven repository (in the build.gradle):

```gradle id="api4"
repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}
```

Then include the mod:

__****Forge:****__
```gradle id="api5"
dependencies {
        implementation fg.deobf("com.github.SpeedyPL.simple_woodcutter:simple_woodcutter-forge:mc-${minimal_minecraft_version}-${simple_woodcutter_version}")
	// example: implementation fg.deobf("com.github.SpeedyPL.simple_woodcutter:simple_woodcutter-forge:mc-1.20.1-1.0.0")
        // (minimal mc version means the lowest version needed for some versions of simple woodcutter, for example there's one version for 1.20.2, 1.20.3 and 1.20.4 so you have to put 1.20.2 there)
}
```

__****Fabric:****__
```gradle id="api5"
dependencies {
        modImplementation "com.github.SpeedyPL.simple_woodcutter:simple_woodcutter-fabric:mc-${minimal_minecraft_version}-${simple_woodcutter_version}"
        // example: modImplementation "com.github.SpeedyPL.simple_woodcutter:simple_woodcutter-fabric:mc-1.20.1-1.0.0"
}
