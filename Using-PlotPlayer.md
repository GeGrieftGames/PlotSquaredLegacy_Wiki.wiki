## This guide is for PlotSquared versions <= 1.12.2
### Overview
PlotPlayer.java is the class PlotSquared uses to represent a player on the server:
https://github.com/IntellectualSites/PlotSquared/blob/master/src/main/java/com/intellectualcrafters/plot/object/PlotPlayer.java

### Getting the PlotPlayer from org.bukkit.entity.Player:
`BukkitUtil.getPlayer(Player player)`    
or     
`PlotPlayer.wrap(Player player)`

### Getting the PlotPlayer from org.bukkit.OfflinePlayer:
`BukkitUtil.getPlayer(OfflinePlayer offline)`    
or     
`PlotPlayer.wrap(OfflinePlayer player)`
You may cast this to `BukkitPlayer` if you need to access the original Player object again

Note: Some functions may not work properly with an offline player, especially if they have never joined before.

### What can you do with a PlotPlayer object:
 - Use them in various PlotSquared functions
 - Set persistent attributes: `plotplayer.setAttribute(String attribute)`
 - Set session only metadata: `plotplayer.setMeta(String key, Object value)`
 - Get the UUID: `plotplayer.getUUID()`