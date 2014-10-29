## If you are not familiar with generators, here's a quick example:
 - **[[Basic example|https://forums.bukkit.org/threads/basic-creating-custom-world-generators.24569/]]**
 - **[[More detail|https://forums.bukkit.org/threads/how-to-create-custom-world-generators.79066/]]**

## How it works with PlotSquared
Each world has it's owner configuration. This is wrapped in a nice PlotWorld class for you.
The default PlotWorld class has some standard settings, but not much.
**([[Click here to take a look|https://github.com/IntellectualCrafters/PlotSquared/blob/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/PlotWorld.java]])**

PlotSquared comes with a **[[DefaultPlotWorld|https://github.com/IntellectualCrafters/PlotSquared/blob/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/generator/DefaultPlotWorld.java]]** class which has all the non generic settings we require for our generator. You are free to use this (through the API), or simply copy it if you just want to tweak a few things.

Each generator also will have it's own **[[PlotManager|https://github.com/IntellectualCrafters/PlotSquared/blob/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/PlotManager.java]]** class which determines things like plot clearing, tessellation based on the configuration of a given PlotWorld class.

There is a **[[DefaultPlotManager|https://github.com/IntellectualCrafters/PlotSquared/blob/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/generator/DefaultPlotManager.java]]** which you can use, or modify to your needs for use in a PlotSquared addon.

^The clearing is a bit funky as it attempts to clear chunks to optimize for larger plots, but you could replace it with a single for loop of block sets if that would suit your needs better.

## PlotSquared ChunkGenerator
With PlotSquared, instead of extending **ChunKGenerator** you will want to extend **PlotGenerator**.
This can be seen being done in our **[[WorldGenerator|https://github.com/IntellectualCrafters/PlotSquared/blob/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/generator/WorldGenerator.java]]** class. 

You will register this PlotGenerator as you would a normal ChunkGenerator in your main class:
``` java
@Override
public ChunkGenerator getDefaultWorldGenerator(String worldName, String id) {
    return new YourPlotGenerator(worldName);
}
```
## Example PlotGenerator classes 
**(free to use/modify for a P^2 addon)**

PlotSquared:
 - **[[WorldGenerator|https://github.com/IntellectualCrafters/PlotSquared/tree/master/PlotSquared/src/main/java/com/intellectualcrafters/plot/generator]]**

AdvPlots generator (schematic based world generation)
 - **[[Schematic generator|http://git.intellectualsites.com/Empire92/SchemGen]]**