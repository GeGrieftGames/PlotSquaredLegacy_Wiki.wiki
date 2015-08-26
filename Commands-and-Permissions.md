**Optional argument:** `[parameter]`  
**Multiple optional arguments:** `[arg1 | arg2 | arg3]`  
**Multiple optional anonymous arguments:** `[arg...]`  
**Required argument:** `<parameter>`  
**Multiple required arguments:** `<arg1 | arg2 | arg3>`  
**Multiple required anonymous arguments:** `<arg...>`  

##Base Permissions
| Permission              | Description                 |
|:-----------------------:|-----------------------------|
| `plots.use`             | Allows user to use commands |
| `plots.worldedit.bypass`| Bypass Worldedit restriction|  
| `plots.admin`           | Admin Permission            |
| `plots.plot.4`          | Limit to 4 claimed plots    |
| [plots.permpack.basic](https://github.com/IntellectualCrafters/PlotSquared/wiki/plots.permpack.basic) | Access to basic plot commands |
| [plots.permpack.basicinbox](https://github.com/IntellectualCrafters/PlotSquared/wiki/plots.permpack.basicinbox)| Access to basic commenting and inbox commands |
| [plots.permpack.basicflags](https://github.com/IntellectualCrafters/PlotSquared/wiki/plots.permpack.basicflags)| Access to the basic flags |

## Admin bypass permissions
### Event bypass
 - plots.admin.build.road
 - plots.admin.build.unowned
 - plots.admin.build.other
 - plots.admin.destroy.road
 - plots.admin.destroy.unowned
 - plots.admin.destroy.other
 - `Bypass destroy and build needs "plots.admin.interact.other" to function.`
 - plots.admin.interact.road
 - plots.admin.interact.unowned
 - plots.admin.interact.other
 - plots.admin.projectile.road
 - plots.admin.projectile.unowned
 - plots.admin.projectile.other
 - plots.admin.pve.road
 - plots.admin.pve.unowned
 - plots.admin.pve.other

### Command bypass
 - plots.admin.command.schematic
 - plots.admin.command.clear
 - plots.admin.command.copy
 - plots.admin.command.debugclear
 - plots.admin.command.delete
 - plots.admin.command.denied
 - plots.admin.command.helpers
 - plots.admin.command.kick
 - plots.admin.command.merge
 - plots.admin.command.paste
 - plots.admin.command.reload
 - plots.admin.command.set
 - plots.admin.command.setowner
 - plots.admin.command.setup
 - plots.admin.command.swap
 - plots.admin.command.trusted
 - plots.admin.command.unclaim
 - plots.admin.command.unlink

### Flag bypass
 - plots.flag.notify-leave.bypass
 - plots.flag.notify-enter.bypass

## Example permissions
The following are an example of some permissions you may give your users.
```
  - plots.use
  - plots.plot.1 #Where 1 is the number of plots allowed to be claimed
  - plots.permpack.basic
  - plots.permpack.basicflags
  - plots.permpack.basicinbox
```

##Permissions

|Command               |Description                                           |Permission                     |
|:--------------------:|:--------------------------------|:---------------------:|
| /plot claim `[schematic]` | Claim a plot | usage: `plots.claim` |
|||plot limit: `plots.plot.<x>` |
|/plot unclaim | Unclaim a plot | `plots.unclaim` |
|/plot auto `[size]` `[schematic]` | Claim the nearest plot | usage: `plots.auto` |
|| `[size]` is in the form x,z | plot limit: `plots.plot.<x>` |
||| claim size: `plots.auto.mega` |
| /plot home `<id` / `alias>` | Go to your plot | `plots.home` |
| /plot visit `<player>`;`[#]` | Visit someone's plot | `plots.visit` |
|| Visit your own plots | `plots.visit.owned` |
|| Visit plots you are trusted on | `plots.visit.shared` |
|| Visit plots that aren't claimed | `plots.visit.unowned` |
|| Visit other people's plots | `plots.visit.other` |
| /plot tp `<alias` / `id` / `player>` | Teleport to a plot | `plots.tp` |
| /plot paste | Pastes a copied plot | `plots.paste` |
| /plot set `<arg>` `<value...>` | Set a plot value | `plots.set` |
| /plot set biome `<value>` | Set the biome for the plot | `plots.set.biome` |
| /plot set wall `<block id>` | Set the wall around the plot | `plots.set.wall` |
| /plot set wall_filling `<block id>` | Set the wall filling around the plot | `plots.set.wall_filling` |
| /plot set floor `<block id>` | Set the plot floor | `plots.set.floor` |
| /plot set alias `<string>` | Set the plot alias/name | `plots.set.alias` |
| /plot set home | Set the plot home to your location | `plots.set.home` |
| /plot set flag `<key>` `[value]` | Set a flag in the plot | usage: `plots.set` and `plots.set.flag` |
|||set flag: `plots.set.flag.``<flag>` |
| /plot clear | Clear your current plot | `plots.clear` |
| /plot delete | Delete your current plot | `plots.delete` |
| /plot merge `<N` / `E` / `S` / `W>` | Merge your plots | `plots.merge` |
| /plot unlink | separate a mega-plot | `plots.unlink` |
| /plot setowner `<player>` | Set the plot owner | `plots.setowner` |
| /plot trust `<player>` | trust a player | `plots.trust ` |
| /plot add `<player>` | add a player to build while the owner is online | `plots.add` |
| /plot deny `<player>` | Deny a player | `plots.deny` |
| /plot remove `<player>` | remove a player from the plot | `plots.remove` |
| /plot untrust `<player>` | untrust a player | `plots.untrust` |
| /plot undeny `<player>` | no longer deny a player from the plot | `plots.undeny` |
| /plot chat `<on`/`off>` | Toggles plot chat | `plots.chat` |
| /plot schematic `<test` / `paste` / `save` / `exportall>` | Paste a schematic in your plot | `plots.schematic` |
||| `plots.schematic.test` |
||| `plots.schematic.paste` |
||| `plots.schematic.save` |
|||(Must be console to exportall) |
| /plot download | Provides a link for a schematic download | `plots.download` |
| /plot kick `<player>` | Kicks a player from your plot | `plots.kick` |
| /plot comment `<admin` / `owner` / `helper` / `trusted` / `everyone>` `<message>`  | Comment on a plot | `plots.comment` |
|||plots.comment.`<tier>` |
| /plot inbox `[tier]` `[clear]``[:#]` | Manage the inbox for a plot | `plots.inbox` |
||| `plots.comment.admin` |
| /plot setup `<world>` `<generator>` | Initializes setup for a plot world | `plots.admin` |
| /plot setup `<value>` | Sets the value for the current setup step | `plots.admin` |
| /plot setup back | Goes back a setup step | `plots.admin` |
| /plot setup cancel | Cancel plot setup | `plots.admin` |
| /plot rate | Rate a plot | `plots.rate` |
| /plot info `[category]` | Display plot info | `plots.info` |
||Categories include: ||
||- helpers ||
||- trusted ||
||- denied ||
||- flags ||
||- biome ||
||- rating ||
||- owner ||
||- id ||
||- alias ||
||- size ||
||`[category]` is an optional parameter ||
| /plot list `<mine` / `shared` / `world` / `all>` | List all plots for a category | `plots.list` |
||| `plots.list.mine` |
||| `plots.list.shared` |
||| `plots.list.world` |
||| `plots.list.top` |
||| `plots.list.all` |
||| `plots.list.unowned` |
||| `plots.list.player` |
| /plot help `[category]` | Get a help menu | `N/A` |
| /plot plugin | Show plugin information | `plots.use` |
| /plot inventory | Open a command inventory | `plots.inventory` |
| /plot reload | Reload configurations | `plots.admin.reload` |
| /plot purge `<world>` `[ID]` `[override]` | Using /plot purge `<x;z|player|unowned|unknown|all>` `<world>` will purge plots for a world| usage: `CONSOLE` |
| /plot database mysql `[host]` `[port]` `[username]` `[password]` `[database]` {prefix} | Convert/Backup Storage | usage: `CONSOLE` |
| /plot database sqlite `[file name]` | Convert/Backup Storage | usage: `CONSOLE` |
| /plot CreateRoadSchematic | Add a road schematic to your world using the road around your current plot | `plots.admin` |


### Debug commands
|Command               |Description                                           |Permission                     |
|:--------------------:|:--------------------------------|:---------------------:|
| /plot debugpaste | Will upload critical config information for easy debugging. | `plots.debugpaste` |
| /plot DebugRoadRegen | Regenerate all the road from the schematic in your current chunk | `plots.debugroadregen` |
| /plot RegenAllRoads | Regenerate all roads in the map | usage: `CONSOLE` |
| /plot DebugClear | Clear a plot using a fast experimental algorithm | `plots.debugclear` |
| /plot debug | Show debug information | `plots.debug` |
| /plot debugloadtest | Will attempt a reload of all plots in the DB | usage: `CONSOLE` |
| /plot debugsavetest | Will attempt a save of all plots on the server | usage: `CONSOLE` |
| /plot debugclaimtest `<world>` `<pos1>` `<pos2>` | pos1 & pos2 are Plot IDs in the format X;YThis command will automatically attempt to claim the plots in the given selection based on the sign for that plot. | usage: `CONSOLE` |

### Cluster commands
|Command               |Description                                           |Permission                     |
|:--------------------:|:--------------------------------|:---------------------:|
| /plot cluster list| list all clusters in your current world | `plots.cluster.list` |
| /plot cluster create `<name>` `<id-bot>` `<id-top>` | create a plot cluster| `plots.cluster.create` |
| /plot cluster sethome | set the home for a plot cluster | `plots.cluster.sethome`  |
| /plot cluster delete [name] | delete a plot cluster | `plots.cluster.delete` |
| /plot cluster resize `<pos1>` `<pos2>` | resize a plot cluster | `plots.cluster.resize` |
| /plot cluster regen `[name]` | regenerate a plot cluster | `plots.cluster.regen` |
| /plot cluster invite `<player>`| invite a player to the cluster | `plots.cluster.invite` |
| /plot cluster kick `<player>` | kick a player from the cluster | `plots.cluster.kick` |
| /plot cluster leave `[name]` | leave a plot cluster | `plots.cluster.leave` |
| /plot cluster helpers `<add|remove>` `<player>` | manage helpers for the cluster | `plots.cluster.helpers` |
| /plot cluster tp `<name>` | teleport to the cluster home| `plots.cluster.tp` |
| /plot cluster info [name] | view cluster info | `plots.cluster.info` |