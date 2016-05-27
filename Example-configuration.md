###Also see:
 - [Flag system](https://github.com/IntellectualSites/PlotSquared/wiki/Usage:-Plot-flags)
 - [Road schematic](https://github.com/IntellectualSites/PlotSquared/wiki/Installation#adding-road-schematics)
 - [Schematic on claim](https://github.com/IntellectualSites/PlotSquared/wiki/Usage:-Schematic-on-claim)
 - [Web interface](https://github.com/IntellectualSites/PlotSquared/wiki/Plot-web-interface)
 - [Plot analysis](https://github.com/IntellectualSites/PlotSquared/wiki/Plot-analysis)
 - [Translation file](https://github.com/IntellectualSites/PlotSquared/wiki/translations)
 - [Style file](https://github.com/IntellectualSites/PlotSquared/wiki/styles)
 - [Commands](https://github.com/IntellectualSites/PlotSquared/wiki/Commands)
 - [Plotme alias](https://github.com/IntellectualSites/PlotSquared/wiki/aliases)

#### version
The version. Useful so we know what version you are using if you provide us with the settings.yml
#### platform
The server type you are using, this will either be Bukkit or Sponge.
#### chunk-processor
See here:
https://github.com/IntellectualCrafters/PlotSquared/wiki/Chunk-processor
#### schematics.save_path
The path to save the schematics. If preceded by a slash `/` root will be the drive. Else root is the server root. So for the PlotSquared schematics folder use `plugins/PlotSquared/schematics`
#### uuid.read-from-disk
ff set to true, the UUIDs will be fetched through the Bukkit API rather than the PlotSquared cache. It's Best to leave this false unless you know what you are doing
#### claim.max-auto-area
The maximum number of plots allowed to be claimed at once (inclusive). 
e.g. Auto claiming a mega plot of 2x2 or 1x4 will result in an area of 4
#### clear.fastmode
If to force use the newer plot clearing algorithm (/plot debugclear). Should be stable for 1.7.10 / 1.8.3, however mostly untested for other versions of Bukkit. This is used in any generator that doesn't provide it's own clearing algorithm
#### clear.auto
See: https://github.com/IntellectualCrafters/PlotSquared/wiki/World-reduction#plot-expiry
#### clear.check-disk
If to use the timestamp on disk (slower) rather than checking the cache first
#### clear.'on'.ban
If to clear plots when a player is banned
#### max_plots
The range permissions are checked for how many plots a player can have
i.e. `plots.plot.<x>`

_Note: The limit permission node is either global or per world depending on the value of `global_limits`_
#### console.color
If color is used in the console
#### teleport.on_login
If to teleport you to your plot on login
#### teleport.on_death
If to teleport you to your plot on death
#### teleport.delay
If to implement a delay before you can teleport. This is cancelled if you are moving or being attacked.
#### debug
If to display debug information during startup or when something goes wrong. Usually best to leave on.
#### clusters.enabled
Will allow plots to be created within clusters, and clusters to be formed in existing plot worlds.
#### plotme-convert.enabled
If to convert from PlotMe on startup
#### plotme-convert.cache-uuids
If to cache UUIDs from PlotMe DB on startup. This does not require the conversion process to be enabled.
#### confirmation.<command>
Will enable command confirmation for a specific command. Confirmation will be bypassed with `plots.confirm.bypass`
#### kill_road_mobs
If enabled, will run a task to automatically clear mobs from the road every 20 ticks (1 second)
#### kill_road_vehicles
If enabled, will run a task to automatically clear vehicles from the road every 20 ticks (1 second)
#### cache.permissions
If to cache player permissions (faster). Players must relog or change world for new PlotSquared permissions to reliably take effect.
#### metrics
If to send anonymous statistics to mcstats.org
For what is collected, see: mcstats.org/plugin/PlotSquared
#### plotme-alias
If to allow use of /plotme
This will not mimic any sub commands. Use the `commands.yml` for control over command aliases:
https://github.com/IntellectualCrafters/PlotSquared/wiki/aliases
#### worldedit.require-selection-in-mask
If to notify users and block worldedit commands instantly if pos1/pos2 is not within the mask.
#### protection.tnt-listener.enabled
If to enable the listener for TNT cannon protection
#### titles
To enable plot titles globally set this to `true`. To turn them off, use `false`.
#### global_limits
If enabled, the plot limit for players is global i.e. When checking how many plots a user is allowed, the sum is from all worlds on the server.
#### UUID.offline
If you want to force PlotSquared to use offline UUIDs. Leave this as it is if you want PlotSquared to auto-detect your UUID options. Versions of Bukkit that do not support UUIDs will automatically be in offline mode.
#### approval.done.restrict-building
If you want to deny building on plots that are marked done.
#### approval.done.counts-towards-limit
Should a done plot count towards the plot limit of a player?
#### chat.fancy
If you want to enable hover- and clickable textoutput from PlotSquared.
#### plotme.alias
If you want `/plotme` to be an alias for `/plot`.