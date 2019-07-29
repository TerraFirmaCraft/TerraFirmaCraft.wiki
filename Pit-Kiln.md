# Pit Kiln
Pit Kiln recipe manager has three methods for recipe manipulation:

```zenscript
PitKiln.addRecipe(String registryName, IIngredient input, IItemStack output)
PitKiln.removeRecipe(IItemStack output)
PitKiln.removeRecipe(String registryName)
```

This is a basic input -> output recipe, so, it works like adding a furnace recipe, but without ticks.