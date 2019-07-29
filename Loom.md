# Loom
Loom recipe manager has three methods for recipe manipulation:

```zenscript
Loom.addRecipe(String registryName, IIngredient input, IItemStack output, String loomTexture)
Loom.removeRecipe(IItemStack output)
Loom.removeRecipe(String registryName)
```

Loom texture is a path(ResourceLocation) to a png texture file. The number of items in input determines the number of steps you take to finish the looming process.