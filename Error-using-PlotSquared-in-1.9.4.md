I'm getting this error with Spigot 1.9.4
git-Spigot-4af49dc-4e19de1 (MC: 1.9.4) (Implementing API version 1.9.4-R0.1-SNAPSHOT)


`[0;33;22mPlotSquared is using online UUIDs[m
[22:58:34] [Server thread/WARN]: java.lang.RuntimeException: java.lang.NoSuchMethodException: net.minecraft.server.v1_9_R2.PacketPlayOutMapChunk.<init>(net.minecraft.server.v1_9_R2.Chunk, boolean, int)
[22:58:34] [Server thread/WARN]: 	at com.intellectualcrafters.plot.util.ReflectionUtils$RefClass.getConstructor(ReflectionUtils.java:335)
[22:58:34] [Server thread/WARN]: 	at com.plotsquared.bukkit.util.SendChunk.<init>(SendChunk.java:53)
[22:58:34] [Server thread/WARN]: 	at com.plotsquared.bukkit.BukkitMain.initPlotQueue(BukkitMain.java:407)
[22:58:34] [Server thread/WARN]: 	at com.intellectualcrafters.plot.PS.<init>(PS.java:253)
[22:58:34] [Server thread/WARN]: 	at com.plotsquared.bukkit.BukkitMain.onEnable(BukkitMain.java:127)
[22:58:34] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:292)
[22:58:34] [Server thread/WARN]: 	at org.bukkit.plugin.java.JavaPluginLoader.enablePlugin(JavaPluginLoader.java:340)
[22:58:34] [Server thread/WARN]: 	at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:405)
[22:58:34] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_9_R2.CraftServer.loadPlugin(CraftServer.java:361)
[22:58:34] [Server thread/WARN]: 	at org.bukkit.craftbukkit.v1_9_R2.CraftServer.enablePlugins(CraftServer.java:321)
[22:58:34] [Server thread/WARN]: 	at net.minecraft.server.v1_9_R2.DedicatedServer.init(DedicatedServer.java:201)
[22:58:34] [Server thread/WARN]: 	at net.minecraft.server.v1_9_R2.MinecraftServer.run(MinecraftServer.java:532)
[22:58:34] [Server thread/WARN]: 	at java.lang.Thread.run(Thread.java:745)
[22:58:34] [Server thread/WARN]: Caused by: java.lang.NoSuchMethodException: net.minecraft.server.v1_9_R2.PacketPlayOutMapChunk.<init>(net.minecraft.server.v1_9_R2.Chunk, boolean, int)
[22:58:34] [Server thread/WARN]: 	at java.lang.Class.getConstructor0(Class.java:3082)
[22:58:34] [Server thread/WARN]: 	at java.lang.Class.getDeclaredConstructor(Class.java:2178)
[22:58:34] [Server thread/WARN]: 	at com.intellectualcrafters.plot.util.ReflectionUtils$RefClass.getConstructor(ReflectionUtils.java:332)
[22:58:34] [Server thread/WARN]: 	... 12 more`