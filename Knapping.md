# Knapping
Clay, Fire Clay and Leather Knapping recipe managers all works the same. Each one has three methods for manipulating recipes:
```zenscript
[Knapping].addRecipe(String registryName, IItemStack output, String... pattern)
[Knapping].removeRecipe(IItemStack output)
[Knapping].removeRecipe(String registryName)

Where [Knapping] = ClayKnapping, FireClayKnapping or LeatherKnapping
```

Pattern must be a closed interval [1, 5]. Each input string is a line of the matrix. Empty spaces indicates where user must click, examples:
<br/>Small Ceramic Vessel:
<pre><br/>" XXX ",
<br/>"XXXXX",
<br/>"XXXXX",
<br/>"XXXXX",
<br/>" XXX "</pre>

<br/>Ingot mold:
<pre><br/>"XXXX",
<br/>"X  X",
<br/>"X  X",
<br/>"XXXX"</pre>