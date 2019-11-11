## This guide is for PlotSquared versions 1.13+
Block buckets allow you to specify however many blocks you want, for every component of a plot. You can specify the block weight, which will determine how likely the block is to be picked from the bucket.

 - `stone,grass_block,cobblestone,sandstone` will automatically infer that there should be 25% of each of the four blocks
 - `stone:50,grass_block:30,sandstone:20` will use 50% of stone, 30% of grass_blockand 20% of sandstone.

_Note: Omitting the weight for any block, and it will be automatically inferred from the other numbers._

### PlotSquared 1.14+ Patterns
Blockstates are in the format `namespace:block[property1=value1,property2=value2]` (The properties and namespace are optional, and `grass_block` will resolve to `minecraft:grass_block[snowy=false]`. [More info](https://minecraft.gamepedia.com/Block_states))

Complex patterns are also accepted:
 - [FAWE Patterns](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns) (If you have FAWE installed)
 - [WorldEdit Patterns](https://worldedit.enginehub.org/en/latest/usage/general/patterns/)

To restrict what blocks are allowed for the patterns, configure the `disallowed-blocks` list in `plugins/WorldEdit/config.yml`, or `plugins/FastAsyncWorldEdit/config-legacy.yml`