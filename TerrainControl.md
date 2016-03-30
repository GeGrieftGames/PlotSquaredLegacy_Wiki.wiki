####For partial plot areas, see [Here](https://github.com/IntellectualCrafters/PlotSquared/wiki/Augmented-Plot-Worlds)
-Needs updating-

##Step 1: Create a world
This will also work with any other generator you have, including a nether/end minecraft world. I have just chosen to use TerrainControl for this tutorial.

Create a world using TerrainControl as usual.
See: https://github.com/MCTCP/TerrainControl/wiki
##Step 2: Recognize with PlotSquared
#### Clusters
If you only want clusters, see the cluster tutorial:
https://github.com/IntellectualCrafters/PlotSquared/wiki/Augmented-Plot-Worlds

#### Augmented:
 - Use /plot setup
 - Choose "Augmented" as the world type
 - Complete the setup

##Step 3: Regenerate your world
If you are using multiverse, I think there may be a command for this. Possibly `/mv regen` ?

Otherwise, you can do it the long way:
 - Stop your server fully
 - Navigate to your root server directory (the place where you have all your worlds and your startup script)
 - Open the folder corresponding to your terraincontrol world
 - Delete the `region` folder
 - Start your server

You should be done now, however if it doesn't work ingame, please create a ticket.

##Image
![http://i.imgur.com/hNymF10.jpg](http://i.imgur.com/hNymF10.jpg)