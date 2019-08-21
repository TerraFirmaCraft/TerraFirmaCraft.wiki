For manipulating Alloy recipes a recipe builder is provided:
```zenscript
//Gets the recipe builder for the specified metal
Alloy.addAlloy(String metal);
//Removes the alloy recipe from registry
Alloy.removeAlloy(String metal);

//Adds metal content to this alloying recipe
AlloyRecipeBuilder.addMetal(String input, double min, double max);
//Finish the recipe, build and register it.
AlloyRecipeBuilder.build();
```

Please refer to [Metals](Metals) for a complete reference on TFC Metals.

Example script:
```zenscript
Alloy.addAlloy("bronze").addMetal("copper", 0.88, 0.92).addMetal("tin", 0.08, 0.12).build();
Alloy.addAlloy("bismuth_bronze").addMetal("copper", 0.5, 0.65).addMetal("bismuth", 0.1, 0.2).addMetal("zinc", 0.2, 0.3).build();
```