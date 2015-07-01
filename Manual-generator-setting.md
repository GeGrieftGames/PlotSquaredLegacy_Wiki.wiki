This may be required if:
 - You used /plot setup, and you DO NOT have Multiverse or MultiWorld installed AND you selected DEFAULT generation
 - The default world (as defined in server.properties) is a PlotWorld

To set the generator:
- navigate to you bukkit.yml file (in the root folder)
- set the generator for the world under the "worlds"
e.g.
```YAML
worlds:
    <world name>:
      generator: PlotSquared
```