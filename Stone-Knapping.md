# Stone Knapping
Stone Knapping recipe manager works a bit different than the other knappers. It has three methods for recipe manipulation:

```zenscript
StoneKnapping.addRecipe(String registryName, IItemStack[] output, String[] rockCategories, String... pattern)
StoneKnapping.removeRecipe(IItemStack output)
StoneKnapping.removeRecipe(String registryName)
```

TFC has 4 rock categories, each one gives different output items depending on which rock you are knapping. By default, this only applied to which rock tool category you get, which translates to how durable the rock tool is. Using this manager, you can add your own output depending on which rock category the user knaps.

The rock categories are:
* sedimentary
* metamorphic
* igneous_intrusive
* igneous_extrusive

Examples of this script: 

```zenscript
// Gives a stone hoe in all rock categories.
StoneKnapping.addRecipe("testrecipe", [<minecraft:stone_hoe>], ["all"], "     ", "XXXX ");
// Gives a stone hoe only in sedimentary category.
StoneKnapping.addRecipe("testrecipe2", [<minecraft:stone_hoe>], ["sedimentary"], "     ", "XXXX ");
// Gives a stone hoe in sedimentary, and a pickaxe in metamorphic.
StoneKnapping.addRecipe("testrecipe3", [<minecraft:stone_hoe>, <minecraft:stone_pickaxe>], ["sedimentary", "metamorphic"], "     ", "XXXX ");
// Gives a stone hoe only in igneous_intrusive and metamorphic.
StoneKnapping.addRecipe("testrecipe4", [<minecraft:stone_hoe>, <minecraft:stone_hoe>], ["igneous_intrusive", "metamorphic"], "     ", "XXXX ");
```