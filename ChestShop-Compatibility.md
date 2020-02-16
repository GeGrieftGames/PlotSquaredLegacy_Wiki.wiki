1. Open your `/plugins/PlotSquared/settings/worlds.yml` file.
2. Find your plotworld. (If you use ChestShop in more than one then apply the following changes to all worlds)
3. Change the following from this:
```YML
    flags: {}
```
to this, the following will allow the usage of all signs in all stances:
```YML
    flags: 
      use: ACACIA_SIGN, ACACIA_WALL_SIGN, BIRCH_SIGN, BIRCH_WALL_SIGN, DARK_OAK_SIGN, DARK_OAK_WALL_SIGN, JUNGLE_SIGN, JUNGLE_WALL_SIGN, LEGACY_SIGN, LEGACY_SIGN_POST, OAK_SIGN, OAK_WALL_SIGN, SPRUCE_SIGN, SPRUCE_WALL_SIGN
```
4. Then use `/plot reload`

**_This also applies to the SignShop Plugin and any plugin which uses signs._**