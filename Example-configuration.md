``` yml
version: 1
schematics:
  save_path: /var/www/schematics
uuid:
  read-from-disk: false
claim:
  max-auto-area: 4
max_plots: 256
console:
  color: true
teleport:
  on_login: false
  delay: 5
debug: true
clusters:
  enabled: false
mob_pathfinding: true
auto_update: false
worldedit:
  require-selection-in-mask: true
plotme-convert:
  enabled: true
kill_road_mobs: false
metrics: true
plotme-alias: false
clear:
  'on':
    ban: false
  check-disk: false
  auto:
    days: -1
    enabled: false
titles: true
UUID:
  offline: false
worlds:
  plotworld:
    plot:
      height: 54
      size: 64
      filling:
      - '1:0'
      floor:
      - '2:0'
      biome: FOREST
      auto_merge: false
      bedrock: true
    wall:
      block: '44:0'
      block_claimed: '44:1'
      filling: '1:0'
      height: 72
    road:
      width: 1
      height: 200
      block: '155:0'
    generator:
      type: 1
      terrain: 2
      plugin: PlotSquared
    event:
      spawn:
        breeding: false
        egg: false
        custom: true
      pvp: false
      pve: false
    economy:
      use: false
      prices:
        claim: 100.0
        sell: 75.0
        merge: 100.0
    world:
      border: false
    schematic:
      file: 'null'
      on_claim: false
      specify_on_claim: false
    chat:
      enabled: false
    flags: {}
    natural_mob_spawning: false
```