# Pit Kiln
Pit Kiln recipe manager has three methods for recipe manipulation:

```zenscript
// Adds a recipe with the given parameters
PitKiln.addRecipe(String registryName, IIngredient input, IItemStack output)
// Removes all recipes that have a given output
PitKiln.removeRecipe(IItemStack output)
// Removes a single recipe by registry name
PitKiln.removeRecipe(String registryName)
```

This is a basic input -> output recipe, so, it works like adding a furnace recipe, but without ticks.