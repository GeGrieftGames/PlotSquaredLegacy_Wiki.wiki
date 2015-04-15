### WORLDS
###### METHOD
GET
###### PATH
/worlds
###### PARAMETERS
 - `world=<name>`
###### EXAMPLE
/worlds?world=plotworld
###### RESULT
``` JSON
[{
 "terrain": 0,
 "home": {
  "default": "5,5",
  "allow-nonmember": false
 },
 "flags": [],
 "pvp": false,
 "economy": false,
 "type": 0,
 "mob-spawning": false,
 "world-border": false,
 "spawn": {
  "breeding": false,
  "custom": false
 },
 "pve": false,
 "worldname": "plotworld",
 "price": {
  "sell": 75,
  "buy": 100
 },
 "allow-signs": true,
 "generator": "PlotSquared",
 "auto-merge": false
}]
```
### PLOTS
###### METHOD
GET
###### PATH
/plots
###### PARAMETERS
 - world=<world>
 - 
 - 
 - 
###### EXAMPLE
/worlds?world=plotworld
###### RESULT
``` JSON

```
### PLOTS
###### METHOD
GET
###### PATH
/plots
###### PARAMETERS
 - world
###### EXAMPLE
/worlds?world=plotworld
###### RESULT
``` JSON

```
### UNIMPLEMENTED
 - clusters
 - comments
 - schematics