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

<pre>Gives a stone hoe in all rock categories.
StoneKnapping.addRecipe("testrecipe", [&lt;minecraft:stone_hoe&gt;], ["all"], "     ", "XXXX ");</pre>
<pre>Gives a stone hoe only in sedimentary category.
StoneKnapping.addRecipe("testrecipe2", [&lt;minecraft:stone_hoe&gt;], ["sedimentary"], "     ", "XXXX ");</pre>
<pre>Gives a stone hoe in sedimentary, and a pickaxe in metamorphic.
StoneKnapping.addRecipe("testrecipe2", [&lt;minecraft:stone_hoe&gt;, &lt;minecraft:stone_pickaxe&gt;], ["sedimentary, metamorphic"], "     ", "XXXX ");</pre>
<pre>Gives a stone hoe only in igneous_intrusive and metamorphic.
StoneKnapping.addRecipe("testrecipe2", [&lt;minecraft:stone_hoe&gt;, &lt;minecraft:stone_hoe&gt;], ["igneous_intrusive, metamorphic"], "     ", "XXXX ");</pre>