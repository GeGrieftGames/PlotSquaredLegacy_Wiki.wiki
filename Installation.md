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

## PlotMe conversion
Please make sure you have completed the steps above
_(For conversion of more than 5000 plots we recommend you use MySQL)_
 - If you are upgrading PlotMe, please wait until after it has updated its database to install PlotSquared _(i.e. run the server with the new PlotMe, and let it do it's thing for a bit)_

#### Step 1: Install PlotSquared
once you start your server with it, PlotMe conversion will automatically take place. PlotSquared will automatically indicate when the conversion process is complete. If you are having any issues with it taking too long, please tell us.
#### Step 2: Deleting PlotMe
Stop your server and delete that pesky "PlotMe.jar".
#### Step 3: Switching Generators
Sometimes PlotSquared will be unable to switch the generators for your plot worlds. If this is the case, you will need to manually switch the generator over while the server is stopped. 

If you have multiverse or multiworld, you can change the generator within the their respective configuration. Otherwise you will need to change the generator to "PlotSquared" in the "Bukkit.yml" which is located in your root folder.

If you start the server without having switched over the generators, you may see a debug message saying: `Plot 'X;Z' in DB for world 'plotworld' does not exist! Please create this world, or remove the plots from the DB!`. This is a gentle reminder that you need to switch the generator over for a world. 
## World Creation
#### [Click here for information on creating partial plot worlds](https://github.com/IntellectualCrafters/PlotSquared/wiki/Augmented-Plot-Worlds)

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