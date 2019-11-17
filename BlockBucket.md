## This guide is for PlotSquared versions 1.13+
Block buckets allow you to specify however many blocks you want, for every component of a plot. You can specify the block weight, which will determine how likely the block is to be picked from the bucket.

 - `stone,grass_block,cobblestone,sandstone` will automatically infer that there should be 25% of each of the four blocks
 - `50%stone,30%grass_block,20%sandstone` will use 50% of stone, 30% of grass_blockand 20% of sandstone.

Blocks can be in the format `namespace:block[property1=value1,property2=value2]` (The properties and namespace are optional, and `grass_block` will resolve to `minecraft:grass_block[snowy=false]`. [More info](https://minecraft.gamepedia.com/Block_states))

Complex patterns are also accepted:
 - [FAWE Patterns](https://github.com/IntellectualSites/FastAsyncWorldEdit-1.13/wiki/Patterns) (If you have FAWE installed)
 - [WorldEdit Patterns](https://worldedit.enginehub.org/en/latest/usage/general/patterns/)

### Disallowed Blocks
To restrict what blocks are allowed for the patterns, configure the `disallowed-blocks` list in `plugins/WorldEdit/config.yml`, or `plugins/FastAsyncWorldEdit/config-legacy.yml`