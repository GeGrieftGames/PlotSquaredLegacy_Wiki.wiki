``` java
import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.Plugin;
import org.bukkit.plugin.java.JavaPlugin;

import com.intellectualcrafters.plot.AbstractFlag;
import com.intellectualcrafters.plot.Flag;
import com.intellectualcrafters.plot.Plot;
import com.intellectualcrafters.plot.api.PlotAPI;
import com.intellectualcrafters.plot.events.PlayerEnterPlotEvent;

public class Main extends JavaPlugin implements Listener {
    PlotAPI plotAPI = null;
    @Override
    public void onEnable() {

        // Get the plugin!
        Plugin plotSquaredPlugin = getServer().getPluginManager().getPlugin("PlotSquared");

        // Checking if PlotSquared is enabled
        if (plotSquaredPlugin!=null && plotSquaredPlugin.isEnabled()) {

            // Here we are getting the plotAPI class which allows us to do a lot of cool things
            plotAPI = new PlotAPI((JavaPlugin) plotSquaredPlugin);
        }
        else {

            // Oh no! PlotSquared is not enabled. As an example, let's send a message to console and disable the plugin.
            // Of course you could move all the PlotSquared related code into another class so you won't have to disable the plugin.
            getServer().getConsoleSender().sendMessage("Plugin 'PlotSquared' not found. Disabling MyPlugin");
            Bukkit.getPluginManager().disablePlugin(this);
        }

        // Adding an AbstractFlag (the key for the flag)
        AbstractFlag abFlag = new AbstractFlag("greeting") {
            
            // The following stuff here is only optional, and allows you to restrict what users can set in the flags:
            
            @Override
            public String parseValue(String value) {
                
                // Only accept woof, dog, cat, meow for the greeting flag
                                
                switch (value.toLowerCase()) {
                    case "woof":
                    case "dog":
                        return "dog"; 
                    case "cat":
                    case "meow":
                        return "cat";
                    default:
                        return null; // Return null the value is invalid
                }
                
                // You could also use a simple if statement e.g.
                
                /*
                if (value.equals("hello")) {
                    return value;
                }
                return null;
                */
            }
            
            
            @Override
            public String getValueDesc() {
                return "You are currently only allowed to set the greeting to: woof, dog, cat, meow"; 
            }
        };
        // We need to now register the flag, as well as the default value ""
        plotAPI.addFlag(abFlag);

        // Don't forget to register your events so you can send players a greeting message!
        getServer().getPluginManager().registerEvents(this, this);
    }

    // Here is the PlayerEnterPlotEvent, there are loads of other events you can hook into, which will be documented on the site.
    @EventHandler
    public void onPlayerEnterPlot(PlayerEnterPlotEvent event) {
        Plot plot = event.getPlot();
        Player player = event.getPlayer();

        // checking if the plot has that flag
        if (plot.settings.getFlag("greeting")!=null) {

            // Get the message
            String message = plot.settings.getFlag("greeting").getValue();

            // Only send a message if it's not blank.
            if (!message.equals("")) {

                // Send the player the message set for that plot
                player.sendMessage(ChatColor.translateAlternateColorCodes('&', message));
            }
        }
    }
}
```