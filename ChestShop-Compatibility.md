## This guide is for PlotSquared versions <= 1.12.2 and 1.13+
ChestShops and PlotSquared currently do work together on 1.14.3 please use an earlier version of Minecraft for right now. 
1. Open your worlds.yml file.
2. Find your plotworld. (If you use ChestShop in more than one then apply the following changes to all worlds)
3. Change the following from this:
4. If you are on 1.14, you have to use string IDs, such as `birch_sign` etc.
```YML
    flags: {}
```
to this:
```YML
    flags: 
      use: 63,68
```
Then use `/plot reload`

**_This also applies to the SignShop Plugin._**