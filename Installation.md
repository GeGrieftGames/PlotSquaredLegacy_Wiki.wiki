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
#### TODO

## Example Config File
[Gist](https://gist.github.com/Uncleleech/a0eed30e1a724b98da74)

```YAML
version: 1
kill_road_mobs: true
web:
  port: 9000
  enabled: false
metrics: true
max_plots: 20
clear:
  auto:
    days: 365
    enabled: false
debug: true
worldguard:
  enabled: false
mob_pathfinding: true
auto_update: false
worlds:
  plotworld:
    plot:
      height: 64
      floor:
      - '2:0'
      biome: FOREST
      size: 32
      filling:
      - '1:0'
      auto_merge: false
    event:
      spawn:
        breeding: false
        egg: false
        custom: true
      pvp: false
      pve: false
    economy:
      use: false
      prices:
        claim: 100.0
        sell: 75.0
        merge: 100.0
    wall:
      height: 64
      filling: '1:0'
      block: '44:0'
    road:
      block: '155:0'
      height: 64
      width: 7
      stripes: '98:0'
      enable_stripes: false
    schematic:
      file: 'null'
      on_claim: false
      specify_on_claim: false
    chat:
      enabled: false
    flags:
      default: []
    natural_mob_spawning: false
```