```zenscript
// Adds a recipe with the given parameters
Heating.addRecipe(String registryName, IItemStack input, IItemStack output, float transformTemp, float maxTemp)
// Removes all recipes that have a given output
Heating.removeRecipe(IItemStack output)
// Removes a single recipe by registry name
Heating.removeRecipe(String registryName)
```
Important things to note:
- `transformTemp` is at which temperature the recipe completely transform the input into the output stack.
- `maxTemp` is at which temperature the input is destroyed.

For a complete reference, check [Heating Temperatures](Heating-Temperatures)