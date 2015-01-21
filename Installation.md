## Initial Setup:
- Download the files (download from plugin page)
- Extract the contents from the zip
- Put "PlotSquared.jar" into your "plugins" directory for the server
- Run the server once to generate the necessary files

## Database Configuration

### Database: SQLite
**Please remember you can only have SQLite or MySQL but not both**

- Navigate to "storage.yml"
- Configure the settings for your SQLite database by setting "sqlite.use" to "true"

### Database: MySQL
**Please remember you can only have MySQL or SQLite but not both**

- Navigate to "storage.yml"
- Configure the settings for your MySQL database
- See here if you have no idea what MySQL is.

## World Creation
(You will need any plot worlds to be using the PlotSquared generator)
### Step 1: Create Configs
To create the configuration 
- `/plot setup {world} {generator}`
- where {world} is the name of the world and {generator} is the generator you are using (Default PlotSquared)
(Of course you could still create the configuration manually if you really wanted to)

### Step 2: Create World  
####Option 1: Creating a world with Multiverse:
`/mv create normal -g PlotSquared`  

####Option 2: Creating a world with Multiworld:
`/mw create PlotSquared`  

####Option 3: Editing the generator using Bukkit.yml:
- navigate to you bukkit.yml file (in the root folder)
- set the generator for the world under the "worlds"
e.g.
```YAML
worlds:
    <world name>:
      generator: PlotSquared
```

## Adding Road Schematics
##### Road schematics are added after world generation. You are also capable of changing the roads whenever you want, however newly created roads are recommended.
First you want to build a road surrounding your plot. If you want to save time, you are only required to create roads on the west, and northwest part of the road relative to the plot. (If you are worried about messing up, it's best just to build the road around the whole plot)

Here is what a road might look like:
![Road schematic](http://i.imgur.com/XeVojbB.png)

Once you have created the road, stand in the plot and execute the following command:

`/plot createroadschematic`


To test the schematic (recommended), stand in some other road not part of the schematic and execute the following command:

`/plot debugroadregen`


If all is well, you can begin regenerating the roads in the entire map. Open up your console and execute the following command (this may take a while):

`/plot regenallroads`

## Example Config File
[Gist](https://gist.github.com/Uncleleech/a0eed30e1a724b98da74)

```YAML
version: 1
teleport:
  on_login: false
UUID:
  offline: false
  read-from-disk: false
clear:
  auto:
    enabled: false
    days: 365
  'on':
    ban: false
worldguard:
  enabled: false
debug: true
claim:
  max-auto-area: 4
mob_pathfinding: true
worldedit:
  require-selection-in-mask: true
plotme-alias: false
plotme-convert:
  enabled: true
schematics:
  save_path: /var/www/schematics
titles: true
uuid:
  api:
    custom: true
    location: http://www.intellectualsites.com/minecraft.php
  fecthing: false
max_plots: 127
auto_update: false
kill_road_mobs: false
metrics: true
worlds:
  plotworld:
    plot:
      height: 64
      biome: FOREST
      size: 32
      filling:
      - '1:0'
      auto_merge: false
      floor:
      - '2:0'
    wall:
      filling: '1:0'
      block_claimed: '44:1'
      height: 64
      block: '44:0'
    event:
      pve: false
      pvp: false
      spawn:
        egg: false
        breeding: false
        custom: true
    road:
      block: '155:0'
      height: 64
      width: 8
    schematic:
      specify_on_claim: false
      on_claim: false
      file: 'null'
    economy:
      prices:
        merge: 100.0
        sell: 75.0
        claim: 100.0
      use: false
    chat:
      enabled: false
    natural_mob_spawning: false
    flags: {}
    world:
      border: true
```