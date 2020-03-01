# Loom
Loom recipe manager has three methods for recipe manipulation:

```zenscript
// Adds a recipe with the given parameters
Loom.addRecipe(String registryName, IIngredient input, IItemStack output, String loomTexture)
// Removes all recipes that have a given output
Loom.removeRecipe(IItemStack output)
// Removes all recipes that have a given output
Loom.removeRecipe(String registryName)
```

Loom texture is a path(`ResourceLocation`) to a png texture file (ie: `minecraft:textures/blocks/wool_colored_white.png`). The number of items in input determines the number of steps you take to finish the looming process.