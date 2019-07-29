# Anvil
The Anvil has three methods for manipulating recipes:

```
Anvil.addRecipe(String registryName, IIngredient input, IItemStack output, int minTier, String... forgeRules)
Anvil.removeRecipe(IItemStack output)
Anvil.removeRecipe(String registryName)
```

Important things to note:
 - Input can't be stacked. Anvils only accept one item per slot.
 - input must be forgeable (please refer to ItemRegistry for registering forging capability to an item).
 - Tiers are 0 = Stone, 1 = Copper, 2 = Bronze, 3 = Wrought Iron, 4 = Steel, 5 = Black Steel and 6 = Red/Blue Steel.
 - A recipe must have 1, 2 or 3 rules. Rules consist of a type (`HIT`, `DRAW`, `PUNCH`, `BEND`, `UPSET`, or `SHRINK`), followed by an order (`ANY`, `NOT_LAST`, `LAST`, `SECOND_LAST`, `THIRD_LAST`), separated by an underscore. As example, `HIT_ANY`, `DRAW_SECOND_LAST`, and `UPSET_NOT_LAST` are valid rule names.