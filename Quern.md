# Quern
Quern recipe manager has three methods for recipe manipulation:

```zenscript
// Adds a recipe with the given parameters
Quern.addRecipe(String registryName, IIngredient input, IItemStack output)
// Removes all recipes that have a given output
Quern.removeRecipe(IItemStack output)
// Removes a single recipe by registry name
Quern.removeRecipe(String registryName)
```

This is a basic input -> output recipe, so, it works like adding a furnace recipe, but without ticks.