java.lang.NullPointerException
	at com.intellectualcrafters.plot.commands.DebugExec.<init>(DebugExec.java:93)
	at com.intellectualcrafters.plot.commands.MainCommand.<init>(MainCommand.java:121)
	at com.intellectualcrafters.plot.commands.MainCommand.getInstance(MainCommand.java:59)
	at com.intellectualcrafters.plot.commands.test.main(test.java:9)
## add
### Description
`Allow a user to build while you are online`
### Usage
`/plot add <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[a]`
### Permissions
#### Primary
plots.add`
#### Sub
`TODO`


## auto
### Description
`Claim the nearest plot`
### Usage
`/plot auto`
#### Required callers
`NONE`
### Aliases
`[a]`
### Permissions
#### Primary
plots.auto`
#### Sub
`TODO`


## bo3
### Description
`Mark a plot as done`
### Usage
`/{label} bo3`
#### Required callers
`NONE`
### Aliases
`[bo2]`
### Permissions
#### Primary
plots.done`
#### Sub
`TODO`


## buy
### Description
`Buy the plot you are standing on`
### Usage
`/plot buy`
#### Required callers
`NONE`
### Aliases
`[b]`
### Permissions
#### Primary
plots.buy`
#### Sub
`TODO`


## chat
### Description
`Toggle plto chant on or off`
### Usage
`/plot chat [on|off]`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.chat`
#### Sub
`TODO`


## claim
### Description
`Claim the current plot you're standing on`
### Usage
`/plot claim`
#### Required callers
`NONE`
### Aliases
`[c]`
### Permissions
#### Primary
plots.claim`
#### Sub
`TODO`


## clear
### Description
`Clear a plot`
### Usage
`/plot clear [id]`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.clear`
#### Sub
`TODO`


## comment
### Description
`Comment on a plot`
### Usage
`/{label} comment`
#### Required callers
`NONE`
### Aliases
`[msg]`
### Permissions
#### Primary
plots.comment`
#### Sub
`TODO`


## condense
### Description
`Condense a plotworld`
### Usage
`/{label} condense`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## confirm
### Description
`Confirm an action`
### Usage
`/{label} confirm`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.use`
#### Sub
`TODO`


## continue
### Description
`Continue a plot that was previously marked as done`
### Usage
`/{label} continue`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.continue`
#### Sub
`TODO`


## copy
### Description
`Copy a plot`
### Usage
`/plot copy <X;Z>`
#### Required arguments
`PlotID` : `-6;3`
#### Required callers
`NONE`
### Aliases
`[copypaste]`
### Permissions
#### Primary
plots.copy`
#### Sub
`TODO`


## createroadschematic
### Description
`Add a road schematic to your world using the roads around your current plot`
### Usage
`/plot createroadschematic`
#### Required callers
`NONE`
### Aliases
`[crs]`
### Permissions
#### Primary
plots.createroadschematic`
#### Sub
`TODO`


## database
### Description
`Convert/Backup Storage`
### Usage
`/plots database [world] <sqlite|mysql|import>`
#### Required callers
`CONSOLE`
### Aliases
`[convert]`
### Permissions
#### Primary
plots.database`
#### Sub
`TODO`


## debug
### Description
`Show debug information`
### Usage
`/plot debug [msg]`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## debugallowunsafe
### Description
`Allow unsafe actions until toggled off`
### Usage
`/plot debugallowunsafe`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugallowunsafe`
#### Sub
`TODO`


## debugclaimtest
### Description
`If you accidentally delete your database, this command will attempt to restore all plots based on the data from plot sighs. Execution time may vary`
### Usage
`/{label} debugclaimtest`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugclaimtest`
#### Sub
`TODO`


## debugclear
### Description
`Clear a plot using a fast experiment algorithm`
### Usage
`/{label} debugclear`
#### Required callers
`NONE`
### Aliases
`[fastclear]`
### Permissions
#### Primary
plots.debugclear`
#### Sub
`TODO`


## debugexec
### Description
`Mutli-purpose debug command`
### Usage
`/{label} debugexec`
#### Required callers
`NONE`
### Aliases
`[exec]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## debugfixflags
### Description
`Attempt to fix all flags for a world`
### Usage
`/plot debugfixflags <world>`
#### Required arguments
`String` : `Example`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugfixflags`
#### Sub
`TODO`


## debugloadtest
### Description
`This debug command will force the reload of all plots in the DB`
### Usage
`/plot debugloadtest`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugloadtest`
#### Sub
`TODO`


## debugpaste
### Description
`Upload settings.yml & latest.log to hastebin`
### Usage
`/plot debugpaste`
#### Required callers
`NONE`
### Aliases
`[dp]`
### Permissions
#### Primary
plots.debugpaste`
#### Sub
`TODO`


## debugroadregen
### Description
`Regenerate all roads based on the road schematic`
### Usage
`/plot debugroadregen`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugroadregen`
#### Sub
`TODO`


## debugsavetest
### Description
`This command will force the recreation of all plots in the DB`
### Usage
`/plot debugsavetest`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.debugsavetest`
#### Sub
`TODO`


## delete
### Description
`Delete a plot`
### Usage
`/plot delete`
#### Required callers
`NONE`
### Aliases
`[dispose, del]`
### Permissions
#### Primary
plots.delete`
#### Sub
`TODO`


## deny
### Description
`Deny a user from a plot`
### Usage
`/plot deny <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[d]`
### Permissions
#### Primary
plots.deny`
#### Sub
`TODO`


## done
### Description
`Mark a plot as done`
### Usage
`/{label} done`
#### Required callers
`NONE`
### Aliases
`[submit]`
### Permissions
#### Primary
plots.done`
#### Sub
`TODO`


## download
### Description
`Download your plot`
### Usage
`/{label} download`
#### Required callers
`NONE`
### Aliases
`[dl]`
### Permissions
#### Primary
plots.download`
#### Sub
`TODO`


## fill
### Description
`Fill or surround a plot in bedrock`
### Usage
`/plot fill`
#### Required callers
`NONE`
### Aliases
`[debugfill]`
### Permissions
#### Primary
plots.fill`
#### Sub
`TODO`


## flag
### Description
`Manage plot flags`
### Usage
`/plot flag <set|remove|add|list|info>  <value>`
#### Required callers
`NONE`
### Aliases
`[f]`
### Permissions
#### Primary
plots.flag`
#### Sub
`TODO`


## help
### Description
`Get this help menu`
### Usage
`/{label} help`
#### Required callers
`NONE`
### Aliases
`[he]`
### Permissions
#### Primary
plots.help`
#### Sub
`TODO`


## home
### Description
`Go to your plot`
### Usage
`/plot home [id|alias]`
#### Required callers
`NONE`
### Aliases
`[h]`
### Permissions
#### Primary
plots.home`
#### Sub
`TODO`


## inbox
### Description
`Review the comments for a plot`
### Usage
`/plot inbox [inbox] [delete <index>|clear|page]`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.inbox`
#### Sub
`TODO`


## info
### Description
`Display plot info`
### Usage
`/plot info <id>`
#### Required callers
`NONE`
### Aliases
`[i]`
### Permissions
#### Primary
plots.info`
#### Sub
`TODO`


## kick
### Description
`Kick a player from your plot`
### Usage
`/{label} kick`
#### Required callers
`NONE`
### Aliases
`[k]`
### Permissions
#### Primary
plots.kick`
#### Sub
`TODO`


## list
### Description
`List plots`
### Usage
`/{label} list`
#### Required callers
`NONE`
### Aliases
`[l]`
### Permissions
#### Primary
plots.list`
#### Sub
`TODO`


## load
### Description
`Load your plot`
### Usage
`/plot restore`
#### Required callers
`NONE`
### Aliases
`[restore]`
### Permissions
#### Primary
plots.load`
#### Sub
`TODO`


## merge
### Description
`Merge the plot you are standing on, with another plot`
### Usage
`/plot merge [direction]`
#### Required callers
`NONE`
### Aliases
`[m]`
### Permissions
#### Primary
plots.merge`
#### Sub
`TODO`


## move
### Description
`Move a plot`
### Usage
`/{label} move`
#### Required arguments
`PlotID` : `-6;3`
#### Required callers
`NONE`
### Aliases
`[debugmove]`
### Permissions
#### Primary
plots.move`
#### Sub
`TODO`


## music
### Description
`Player music in a plot`
### Usage
`/plot music`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.music`
#### Sub
`TODO`


## plugin
### Description
`Show plugin information`
### Usage
`/{label} plugin`
#### Required callers
`NONE`
### Aliases
`[version]`
### Permissions
#### Primary
plots.use`
#### Sub
`TODO`


## purge
### Description
`Purge all plots for a world`
### Usage
`/{label} purge`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## rate
### Description
`Rate the plot`
### Usage
`/plot rate [#|next]`
#### Required callers
`NONE`
### Aliases
`[rt]`
### Permissions
#### Primary
plots.rate`
#### Sub
`TODO`


## regenallroads
### Description
`Regenerate all roads in the map using the set road schematic`
### Usage
`/plot regenallroads <world>`
#### Required arguments
`String` : `Example`
#### Required callers
`CONSOLE`
### Aliases
`[rgar]`
### Permissions
#### Primary
plots.regenallroads`
#### Sub
`TODO`


## reload
### Description
`Reload configurations`
### Usage
`/plot reload`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin.command.reload`
#### Sub
`TODO`


## remove
### Description
`Remove a player from a plot`
### Usage
`/plot remove <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[r]`
### Permissions
#### Primary
plots.remove`
#### Sub
`TODO`


## save
### Description
`Save your plot`
### Usage
`/{label} save`
#### Required callers
`NONE`
### Aliases
`[backup]`
### Permissions
#### Primary
plots.save`
#### Sub
`TODO`


## schematic
### Description
`Schematic command`
### Usage
`/plot schematic <arg...>`
#### Required callers
`NONE`
### Aliases
`[sch]`
### Permissions
#### Primary
plots.schematic`
#### Sub
`TODO`


## set
### Description
`Set a plot value`
### Usage
`/plot set <biome|alias|home|flag> <value...>`
#### Required callers
`NONE`
### Aliases
`[s]`
### Permissions
#### Primary
plots.set`
#### Sub
`TODO`


## setowner
### Description
`Set the plot owner`
### Usage
`/plot setowner <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[so]`
### Permissions
#### Primary
plots.set.owner`
#### Sub
`TODO`


## setup
### Description
`Setup wizard for plot worlds`
### Usage
`/plot setup`
#### Required callers
`NONE`
### Aliases
`[create]`
### Permissions
#### Primary
plots.admin.command.setup`
#### Sub
`TODO`


## swap
### Description
`Swap two plots`
### Usage
`/{label} swap`
#### Required callers
`NONE`
### Aliases
`[switch]`
### Permissions
#### Primary
plots.swap`
#### Sub
`TODO`


## target
### Description
`Target a plot with your compass`
### Usage
`/plot target <X;Z|nearest>`
#### Required arguments
`PlotID` : `-6;3`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.target`
#### Sub
`TODO`


## template
### Description
`Create or use a world template`
### Usage
`/plot template [import|export] <world> <template>`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## toggle
### Description
`Toggle per user settings`
### Usage
`/plot toggle <setting>`
#### Required callers
`NONE`
### Aliases
`[attribute]`
### Permissions
#### Primary
plots.use`
#### Sub
`TODO`


## tp
### Description
`Teleport to a plot`
### Usage
`/plot tp <alias|id>`
#### Required arguments
`String` : `Example`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.tp`
#### Sub
`TODO`


## trim
### Description
`Delete unmodified portions of your plotworld`
### Usage
`/plot trim`
#### Required callers
`CONSOLE`
### Aliases
`[]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## trust
### Description
`Allow a player to build in a plot`
### Usage
`/plot trust <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[t]`
### Permissions
#### Primary
plots.trust`
#### Sub
`TODO`


## unclaim
### Description
`Unclaim a plot`
### Usage
`/plot unclaim`
#### Required callers
`NONE`
### Aliases
`[]`
### Permissions
#### Primary
plots.unclaim`
#### Sub
`TODO`


## undeny
### Description
`Remove a denied user from a plot`
### Usage
`/plot undeny <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[ud]`
### Permissions
#### Primary
plots.undeny`
#### Sub
`TODO`


## unlink
### Description
`Unlink a mega-plot`
### Usage
`/plot unlink`
#### Required callers
`NONE`
### Aliases
`[u, unmerge]`
### Permissions
#### Primary
plots.unlink`
#### Sub
`TODO`


## untrust
### Description
`Remove a trusted user from a plot`
### Usage
`/plot untrust <player>`
#### Required arguments
`PlayerName` : `Dinnerbone`
#### Required callers
`NONE`
### Aliases
`[ut]`
### Permissions
#### Primary
plots.untrust`
#### Sub
`TODO`


## update
### Description
`Update PlotSquared`
### Usage
`/plot update`
#### Required callers
`NONE`
### Aliases
`[updateplugin]`
### Permissions
#### Primary
plots.admin`
#### Sub
`TODO`


## visit
### Description
`Visit someones plot`
### Usage
`/plot visit <player|aliases|world|id> [#]`
#### Required arguments
`String` : `Example`
#### Required callers
`NONE`
### Aliases
`[v]`
### Permissions
#### Primary
plots.visit`
#### Sub
`TODO`


