## Initial Setup:
- Download the files (download from plugin page)
- Extract the contents from the zip (if it's in a zip file)
- Put "PlotSquared.jar" into your "plugins" directory for the server
- Run the server once to generate the necessary files

## Database Configuration

### Database: SQLite
If you do not have a MySQL database, storage should automatically be set for SQLite and you may skip this step.

### Database: MySQL
**Please remember that you can use MySQL or SQLite, but not both at the same time. **
**Also note that you can convert to MySQL at any time using the `/plot database` command**
- Navigate to "storage.yml"
- Configure the settings for your MySQL database

## PlotMe conversion (Optional)
 - Please make sure you have completed the steps above
 - If everything goes well, it will convert all plots, copy over the configuration, and reconfigure your Multiverse settings (it should take less than a minute for 100,000 plots)

#### Step 1: Install PlotSquared/Delete PlotMe.jar
Delete `PlotMe.jar`. This is required if you have version 0.15, 0.15.1 or 0.15.2-SNAPSHOT of PlotMe, as those versions will [try to prevent](https://github.com/WorldCretornica/PlotMe-Core/blob/73440da224b4b7f655c774e683780e771ffea379/src/bukkit/java/com/worldcretornica/plotme_core/bukkit/PlotMe_CorePlugin.java#L27-L30) you from converting. Once you start your server with it, PlotMe conversion will automatically take place. PlotSquared will indicate when the conversion process is complete. If you are having any issues with it taking too long, please tell us.

#### Step 2: Switching Generators
Sometimes PlotSquared will be unable to switch the generators for your plot worlds. If this is the case, you will need to manually switch the generator over while the server is stopped. 

If you have Multiverse or MultiWorld, you can change the generator within the their respective configuration. Otherwise you will need to change the generator to "PlotSquared" in the "Bukkit.yml" which is located in your root folder.

If you start the server without having switched over the generators, you may see a debug message saying: `Plot 'X;Z' in DB for world 'plotworld' does not exist! Please create this world, or remove the plots from the DB!`. This is a gentle reminder that you need to switch the generator over for a world. 

#### Step 3: Permissions
One thing that isn't converted is permissions. If you are a typical creative server, you can likely just go with the following perms:
 - plots.permpack.basic
 - plots.plot.#

(where # is the number of allowed plots)
See the permissions page for more information.

#### Step 4: Optimizing your worlds:
[See here](https://github.com/IntellectualCrafters/PlotSquared/wiki/World-reduction)
## World Creation
####[Tutorial: Custom Augmented](https://github.com/IntellectualCrafters/PlotSquared/wiki/TerrainControl)
 - Tutorial for using a non PlotSquared generator such as TerrainControl  

####[Tutorial: Partial Augmented](https://github.com/IntellectualCrafters/PlotSquared/wiki/Augmented-Plot-Worlds)
 - Tutorial for adding plot clusters to an existing world  

#### Optional: Generate a world with a schematic already in the plot:
Navigate to the following directory:
`plugins\PlotSquared\schematics\GEN_ROAD_SCHEMATIC\<world>`
You may need to create the directories if they do not exist (case sensitive).
 - Replace `<world>` with the name of your world

Put a schematic called `plot.schematic` in the folder, then generate the world (see below).
_Note: the schematic pastes from the plot height defined in the worlds.yml_
####Option 1: Creating a world with Multiverse:
`/mv create <world> normal -g PlotSquared`

It will also accept several arguments:
 - `s` or `size` (plot size)
 - `g` or `gap` (road width)
 - `h` or `height` (plot height)
 - `f` or `floor` (plot floor block)
 - `m` or `main` (plot main block)
 - `w` or `wall` (plot wall block)
 - `b` or `border` (plot border block)

Examples:
 - `/mv create <world> normal -g PlotSquared:size=64`
 - `/mv create <world> normal -g PlotSquared:h=64,main=5:2`

####Option 2: Creating a world with Multiworld:
`/mw create <world> plugin:PlotSquared`  

####Option 3: Using the area create command
Use `/plot area create <world>[:name] [modifiers]`
e.g.
 - `/plot area create plotworld size=24`
 - `/plot area create worldname:areaname type=2 terrain=2`

Modifiers:
 - `s` or `size` (plot size)
 - `g` or `gap` (road width)
 - `h` or `height` (plot height)
 - `f` or `floor` (plot floor block)
 - `m` or `main` (plot main block)
 - `w` or `wall` (plot wall block)
 - `b` or `border` (plot border block)
 - `type` (0=infinite plots,1=plots with vanilla terrain,2=partial plotworld)
 - `terrain` (0=flat,1=ores,2=only road,3=entirely vanilla)

(Note: The terrain modifier can only be applied to type 1 or 2 worlds)
####Option 4: Using the setup command
 - Use the command: `/plot setup`

#### Manual generation setting
This is required if the DEFAULT world (as defined in server.properties) is using the PlotSquared generator, or you don't have Multiverse or MultiWorld installed: [**Click Here**](https://github.com/IntellectualCrafters/PlotSquared/wiki/Manual-generator-setting)

## Adding Road Schematics
##### Road schematics are added after world generation. You are also capable of changing the roads whenever you want, however newly created roads are recommended.
First you want to build a road surrounding your plot. If you want to save time, you are only required to create roads on the west, and northwest part of the road relative to the plot. (If you are worried about messing up, it's best just to build the road around the whole plot)

Here is what a road might look like:
![Road schematic](http://i.imgur.com/XeVojbB.png)

Once you have created the road, stand in the plot and execute the following command:

`/plot createroadschematic`


To test the schematic (recommended), stand in some other road not part of the schematic. Te following will regenerate the road in the chunk you are standing in:

`/plot debugroadregen`


If all is well, you can begin regenerating the roads in the entire map. Open up your console and execute the following command (this may take a while / also causes lag spikes):

`/plot regenallroads <world> [height]`
 - The height option, if specified, changes the amount of air to paste above the schematic.    

## Example configuration:
[Click Here](https://github.com/IntellectualCrafters/PlotSquared/wiki/Example-configuration)