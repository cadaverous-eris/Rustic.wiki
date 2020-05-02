Rustic now includes CraftTweaker Integration so that modpack makers can add and remove recipes for my custom crafting systems.

***

## Crushing Tub Recipes ##
To add recipes, use  
    `mods.rustic.CrushingTub.addRecipe(output, byproduct, input);`  
where _output_ is a fluidstack, and _byproduct_ and _input_ are both itemstacks. _byproduct_ can be `null`.  
To remove recipes, use  
    `mods.rustic.CrushingTub.removeRecipe(output, input);`  
where _output_ is a fluidstack, and _input_ is an itemstack.

## Evaporating Basin Recipes ##
To add recipes, use  
    `mods.rustic.EvaporatingBasin.addRecipe(output, input);`  
where _output_ is an itemstack, and _input_ is a fluidstack.  
To remove recipes, use  
    `mods.rustic.EvaporatingBasin.removeRecipe(output);`  
where _output_ is a fluidstack.

## Alchemy Recipes ##
As of version 0.3.12, in order to use elixir itemstacks with custom effects in your scripts, you need to use the new format for elixirs. The format is:

    {ElixirEffects:[{Effect:"[effect registry name]", Duration:[insert duration here], Amplifier:[insert amplifier here]}]}

To add simple alchemy recipes (2 ingredients or fewer, no modifier), use  
    `mods.rustic.Condenser.addRecipe(output, input1, input2);`  
where _output_, _input1_, and _input2_ are all itemstacks.  
To add advanced alchemy recipes (3 ingredients or fewer, optional modifier), use  
    `mods.rustic.Condenser.addRecipe(output, itemstack[] inputs, modidifier);`  
where _output_, _modifier_, and all the elements in the input array are itemstacks. _modifier_ can be null, and _inputs_ can be 1-3 elements in length.  
To remove recipes, use  
    `mods.rustic.Condenser.removeRecipe(output);`  
where _output_ is an itemstack.

## Examples of Recipe Additions ##
#### Crushing Tub ####
```
mods.rustic.CrushingTub.addRecipe(<liquid:water> * 125, null, <minecraft:melon> * 1);
```
#### Drying Basin ####
```
mods.rustic.EvaporatingBasin.addRecipe(<minecraft:sugar> * 1, <liquid:oliveoil> * 750);
```
#### Alchemy ####
```
val slownessElixir = <rustic:elixir>.withTag({ElixirEffects: [{Effect: "minecraft:slowness", Duration: 1800, Amplifier: 0}]});
val slownessExtendedElixir = <rustic:elixir>.withTag({ElixirEffects: [{Effect: "minecraft:slowness", Duration: 4800, Amplifier: 0}]});

mods.rustic.Condenser.addRecipe(slownessElixir, <minecraft:web>, <minecraft:vine>);
mods.rustic.Condenser.addRecipe(slownessExtendedElixir, [<minecraft:web>, <minecraft:vine>], <rustic:horsetail>);
```
