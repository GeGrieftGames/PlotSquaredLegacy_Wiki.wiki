## This guide is for PlotSquared versions <= 1.12.2 and 1.13+
![Flag system](https://i.imgur.com/mYxGJYv.jpg)
## Description
The extensive flagging system allows you to do all sorts of things such as setting the plot weather. 

Setting a flag is easy, just use `/plot set flag <flag> <value>`. For a boolean flag, the value would either be 'true' or 'false'. 

As an alias, you can also use `/plot set <flag> <value>`

To bring up a list of flags use `/plot flag list`

## Default flags
_**PlotSquared (and generally all updated plugins) for 1.13+ require the use of Item ID**_ names. _**The old ID numbers are valid only for 1.12.2 and older.  Please ensure you update your PlotSquared configs as needed!**_  
A full list of item ID numbers and current names for manual conversion can be found at:
https://github.com/Phoenix616/IDConverter/blob/master/mappings/src/main/java/de/themoep/idconverter/IdMappings.java

You can set default flags per world in the `worlds.yml`. Default flags will be present in each claimed plot unless a different value is manually set for that plot. The following is an example of setting the `use` flag to allow interaction with doors, and trapdoors, levers, gates, pressure plates, buttons and trip wires:
## 1.13 and *newer*
```YML
worlds:
  <world>:
    flags:
      use: "oak_door,iron_trapdoor,lever,acacia_fence_gate,light_weighted_pressure_plate,oak_button,tripwire"
```
*where `<world>` indicates the name of that plotworld.  (The example list is truncated in size here due to length issues)  
*Each variant of an item will need to be added separately, as before, but now the full name must be used.
## 1.12.2 and *older*
```YML
worlds:
  <world>:
    flags:
      use: "64,71,96,167,193,194,195,196,197,77,143,69,70,72,147,148,107,183,184,185,186,187,132"
```
*where `<world>` indicates the name of that plotworld.
Ids: http://minecraft-ids.grahamedgecombe.com/
## Flag types:
#### - String
Accepts any letter, number, space, color codes, and a few symbols. 
#### - String (restricted)
Usually only accepts a few specific values (See in game documentation)
#### - Boolean
Accepts `true` or `false`
#### - Long
Accepts a positive whole number (can be large)
#### - Interval
Two sets of numbers e.g. `53 6` or `7 93`
#### - UnsignedInteger
A positive whole numer, e.g. `43`
#### - BlockList
A list of blocks, supporting both legacy numerical IDs and new string IDs e.g.
 - `grass_block` for grass blocks
 - `7` for bedrock
 - `7,3` for bedrock and dirt
 - `35:14,35:15` for red and black wool
The block list does not accept block names, only id and data.

## Flags
### Notification
 - [titles](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-titles)
 - [greeting](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-greeting)
 - [farewell](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-farewell)
 - [description](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-description)
 - [notify-enter](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-notify-enter)
 - [notify-leave](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-notify-leave)

### Attributes
 - [feed](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-feed)
 - [heal](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-heal)
 - [invincible](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-invincible)
 - [instabreak](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-instabreak)
 - [fly](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-fly)
 - [gamemode](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-gamemode)
 - [time](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-time)
 - [weather](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-weather)
 - [music](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-music)
 - [sleep](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-sleep)
 - [disable-physics](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-disable-physics)
 - [deny-teleport](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-deny-teleport)
 - [grass-grow](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-grass-grow)
 - [ice-melt](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-ice-melt)
 - [mycel-grow](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-mycel-grow)
 - [snow-melt](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-snow-melt)
 - [vine-grow](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-vine-grow)

### Caps
 - [mob-cap](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-mob-cap)
 - [animal-cap](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-animal-cap)
 - [hostile-cap](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-hostile-cap)
 - [entity-cap](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-entity-cap)
 - [vehicle-cap](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-vehicle-cap)
 - [misc-cap](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-misc-cap)

### Items
 - [item-drop](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-item-drop)
 - [drop-protection](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-drop-protection)

### Boolean protection
 - [pve](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-pve)
 - [pvp](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-pvp)
 - [deny-exit](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-deny-exit)
 - [explosion](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-explosion)
 - [player-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-player-interact)
 - [hostile-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-hostile-interact)
 - [hostile-attack](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-hostile-attack)
 - [animal-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-animal-interact)
 - [animal-attack](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-animal-attack)
 - [tamed-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-tamed-interact)
 - [tamed-attack](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-tamed-attack)
 - [misc-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-misc-interact)
 - [hanging-place](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-hanging-place)
 - [hanging-break](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-hanging-break)
 - [vehicle-use](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-vehicle-use)
 - [vehicle-place](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-vehicle-place)
 - [vehicle-break](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-vehicle-break)
 - [redstone](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-redstone) 
 - [device-interact](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-device-interact) 
 - [liquid-flow](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-liquid-flow)
 - [block-burn](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-block-burn)
 - [block-ignition](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-block-ignition)
 - [fire-spread](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-fire-spread)
 - [mob-place](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-mob-place)
 - [snow-form](https://github.com/IntellectualSites/PlotSquared/wiki/Flag:-snow-form)

### Block protection (list based)
 - [place](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-place)
 - [break](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-break)
 - [use](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-use)

### Misc
 - [forcefield](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-forcefield)
 - [modified-blocks](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-modified)
 - [price](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-price)
 - [no-worldedit](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:no-worldedit)
 - [blocked-cmds](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-blocked-cmds)
 - [server-plot](https://github.com/IntellectualCrafters/PlotSquared/wiki/Flag:-server-plot)