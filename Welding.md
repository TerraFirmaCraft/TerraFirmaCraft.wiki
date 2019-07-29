# Welding
Welding recipe manager has three methods for recipe manipulation:

<br/>**addRecipe**(String registryName, IIngredient input1, IIngredient input2, IItemStack output, int minTier)
<br/>**removeRecipe**(IItemStack output)
<br/>**removeRecipe**(String registryName)

As with anvil recipes, the same rules for input applies here. The input must be forgeable(please refer to ItemRegistry for registering forging capability to an item) and can't be stacked.