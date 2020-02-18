1. Open your `/plugins/PlotSquared/settings/worlds.yml` file.
2. Find your plotworld. (If you use ChestShop in more than one then apply the following changes to all worlds)
3. Change the following from this:
```YML
    flags: {}
```
to this:
```YML
    flags: 
      use: ACACIA_SIGN, ACACIA_WALL_SIGN
```
4. This will let players interact with acacia signs and acacia signs on walls. If you want to add more signs, you need to add them A link to the valid material names can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
5. Then use `/plot reload`

**_This also applies to the SignShop Plugin and any plugin which uses signs._**