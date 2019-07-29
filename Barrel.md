# Barrel
Barrel recipe manager has three methods for manipulating recipes:

<br/>**addRecipe**(String registryName, **@Optional** IIngredient itemInput, ILiquidStack fluidInput, **@Optional** IItemStack itemOutput, **@Optional** ILiquidStack fluidOutput, int hours)
<br/>**removeRecipe**(**@Optional** IItemStack outputItem, **@Optional** ILiquidStack outputLiquid)
<br/>**removeRecipe**(String registryName)

At least one output(liquid or item) must be supplied, for both removing and adding recipes.