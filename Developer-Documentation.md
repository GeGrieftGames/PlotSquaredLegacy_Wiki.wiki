## API Documentation for PlotSquared up to 1.12.2, for 1.13 check the main page of the wiki
# Maven
Repository: `http://ci.athion.net/job/PlotSquared-Legacy/ws/mvn/`  
Dependency: `com.plotsquared:plotsquared-api:<version>` or `com.plotsquared:plotsquared-api:latest`    
# Gradle
You can compile PlotSquared with gradle, which is included with this repository:    
$ `gradlew setupDecompWorkspace`        
$ `gradlew build` OR `gradle :Bukkit:build`    
## Useful classes
[[PlotAPI|https://github.com/IntellectualSites/PlotSquared/blob/master/Bukkit/src/main/java/com/intellectualcrafters/plot/api/PlotAPI.java]]  
[[PlotPlayer|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/object/PlotPlayer.java]]    
[[Plot|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/object/Plot.java]]    
[[FlagManager|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/flag/FlagManager.java]]  
[[MainUtil|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/MainUtil.java]]  
[[SchematicHandler|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/SchematicHandler.java]]  
[[ChunkManager|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/ChunkManager.java]]  
[[UUIDHandler|https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/UUIDHandler.java]]
## Tutorials
[Scripting with javascript](https://github.com/IntellectualSites/PlotSquared/wiki/Scripting)    
[[Getting an instance of PlotSquared]]    
[[Adding a subcommand]]    
[[Adding custom flags]]  
[[Using the PlotAPI class]]  
[[Using PlotPlayer]]    
[[Adding a custom world generator]]   

## Developer Stuff
[Github](https://github.com/IntellectualCrafters/PlotSquared) - Source code

## Terminology:
#### Plot area:
A plot area is any area that PlotSquared will manage/handle. If this is an infinite plot world, the entire world is considered to be a plot area. If you use plot clusters, then only part of the world will be a plot area, and anything outside this area will not be handled by PlotSquared.

See: [MainUtil.java](https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/MainUtil.java)#isPlotArea(...)

#### Clusters
Clusters can be created within existing plot areas, or they can be created in a previously non-plot world, which will in turn create it's own plot area.

See: [ClusterManager.java](https://github.com/IntellectualSites/PlotSquared/blob/master/src/main/java/com/intellectualcrafters/plot/util/ClusterManager.java)
See: [PS.java](https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/PS.java(...)

(The cluster stuff is a bit complicated code wise right now, this will be simplified in future)

#### Road
A road is what separates each plot, and includes the wall around each plot. Attempting to get a plot at this location will return null.

See: [MainUtil.java](https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/MainUtil.java)#isPlotRoad(...)

#### Plot
A plot can be claimed or unclaimed. Getting a plot at a location where one isn't claimed will return a new unowned plot object.

See: [MainUtil.java](https://github.com/IntellectualSites/PlotSquared/blob/master/Core/src/main/java/com/intellectualcrafters/plot/util/MainUtil.java)#getPlot(...)

>If you have made a tutorial, or an addon for PlotSquared, and want us to link it here, please create a ticket. We'd really appreciate it!