# Anvil
The Anvil has three methods for manipulating recipes:

<br/>**addRecipe**(String registryName, IIngredient input, IItemStack output, int minTier, String... forgeRules)
<br/>**removeRecipe**(IItemStack output)
<br/>**removeRecipe**(String registryName)

<br/>Adding a recipe must respect the following rules:

<br/>Input can't be stacked. Anvils only accept one item per slot. Also the input must be forgeable(please refer to ItemRegistry for registering forging capability to an item).
<br/>The tier is: 0-Stone, 1-Copper, 2-Bronze, 3-Wrought Iron, 4-Steel, 5-Black Steel and 6-Red/Blue Steel.
<br/>Forge rules must be a closed interval [1, 3]. Please use the following list to define the forge steps:
* HIT_ANY
* HIT_NOT_LAST
* HIT_LAST
* HIT_SECOND_LAST
* HIT_THIRD_LAST
* DRAW_ANY
* DRAW_LAST
* DRAW_NOT_LAST
* DRAW_SECOND_LAST
* DRAW_THIRD_LAST
* PUNCH_ANY
* PUNCH_LAST
* PUNCH_NOT_LAST
* PUNCH_SECOND_LAST
* PUNCH_THIRD_LAST
* BEND_ANY
* BEND_LAST
* BEND_NOT_LAST
* BEND_SECOND_LAST
* BEND_THIRD_LAST
* UPSET_ANY
* UPSET_LAST
* UPSET_NOT_LAST
* UPSET_SECOND_LAST
* UPSET_THIRD_LAST
* SHRINK_ANY
* SHRINK_LAST
* SHRINK_NOT_LAST
* SHRINK_SECOND_LAST
* SHRINK_THIRD_LAST