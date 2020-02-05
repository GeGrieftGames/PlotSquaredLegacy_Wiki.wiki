This may be required if:
 - You used /plot setup, and you DO NOT have Multiverse or MultiWorld installed AND you selected DEFAULT generation (Multiverse is recommended!)
 - The default world (as defined in server.properties) is a PlotWorld
 - Your world stops recognizing itself as a PlotWorld

To set the generator:
- navigate to your bukkit.yml file (in the root folder)
- set the generator for the world under the "worlds" (you will need to create the section if it doesn't exist)
e.g.
```YAML
worlds:
    <world name>:
      generator: PlotSquared
```