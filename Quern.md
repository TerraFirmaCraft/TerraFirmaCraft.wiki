# Quern
Quern recipe manager has three methods for recipe manipulation:

```zenscript
Quern.addRecipe(String registryName, IIngredient input, IItemStack output)
Quern.removeRecipe(IItemStack output)
Quern.removeRecipe(String registryName)
```

This is a basic input -> output recipe, so, it works like adding a furnace recipe, but without ticks.