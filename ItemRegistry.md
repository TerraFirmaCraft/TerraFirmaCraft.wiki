ItemRegistry adds TFC capabilities to items outside TFC's realm.

```zenscript
// Register item size and weight. This changes how much a stack can hold.
ItemRegistry.registerItemSize(IIngredient input, String size, String weight);
// Register item heat capability and if this item is forgeable (eg: can be used in anvil).
ItemRegistry.registerItemHeat(IIngredient input, float heatCapacity, float meltTemp, boolean forgeable);
// Register item food stats
ItemRegistry.registerFood(IIngredient input, float[] nutrients, float calories, float water, float decay);
// Register armor stats
ItemRegistry.registerArmor(IIngredient input, float crushingModifier, float piercingModifier, float slashingModifier);
// Register item as a fuel for fire pit or forge
ItemRegistry.registerFuel(IItemStack itemStack, int burnTicks, float temperature, boolean forgeFuel)
// Register a recipe for what output the item gives if melt (eg: what cooked item wields from cooking raw food).
ItemRegistry.registerHeatRecipe(IItemStack input, IItemStack output);
```

Things to note:
 - Sizes [`TINY`, `VERY_SMALL`, `SMALL`, `NORMAL`, `LARGE`, `VERY_LARGE` , `HUGE`]
 - Weights [`LIGHT`, `MEDIUM`, `HEAVY`]
 - Heat capacity determines how fast an item cools down/heat up. Wrought Iron is 0.35.
 - Melt temperature is at which temperature the item is melt. Wrought Iron is 1535 `Brilliant White`. Bronze is 950 `Orange`