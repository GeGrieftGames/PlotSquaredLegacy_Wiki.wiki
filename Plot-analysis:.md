This page is a work in progress: Please create a ticket regarding any questions you would like covered in this page:
https://github.com/IntellectualSites/PlotSquared/issues

### What is plot analysis?
Plot analysis is used to better determine the quality of plots specifically for plot clearing. It can be configured manually, or calibrated based on existing plot ratings.

It is part of the plot expiry system, and is optional check on top of clearing plots older than a set number of days.

### Why is this better than the previous blocks modified?
The number of changed blocks is not an accurate way to gauge the quality of the plot. Players could spam blocks, or in the case of worldedit, set the plot to a blob of stone. Using plot analysis, it correlates 10 different metrics to plot quality and hopefully be a better determination of quality builds without having to manually look at each one.

### How do I calibrate plot analysis?
In the `settings.yml` there is a section for auto clearing:
``` yml
clear:
  auto:
    # If auto clearing is enabled
    enabled: true

    # If the threshold is set to -1, all plots will be cleared
    # Otherwise, any expired plot less than this threshold will be cleared
    threshold: -1

    # This section can be auto calibrated, or done yourself
    calibration:
      changes_sd: 64
      variety_sd: 1
      faces_sd: 32
      air: 0
      faces: 2
      changes: 1
      data_sd: 1
      variety: 1
      air_sd: 0
      data: 32
    
    # The interval at which plots are cleared (lower is faster)
    clear-interval-seconds: 10
    
    # Any plot older than this will be checked and possibly cleared
    days: 7
```

If you only want to clear plots based on the number of changes, set all the metrics to 0 except "changes". Then set the complexity accordingly. The changes metrics is 100 * average per column (there are 256 blocks per column). If you want for instance to clear any plot that had less than 7 blocks changed per column, you would do the following `(note that 7 -> 700 for the threshold)`:

``` yml
clear:
  auto:
    # If auto clearing is enabled
    enabled: true

    # If the threshold is set to -1, all plots will be cleared
    # Otherwise, any expired plot less than this threshold will be cleared
    threshold: 700

    # This section can be auto calibrated, or done yourself
    calibration:
      changes_sd: 0
      variety_sd: 0
      faces_sd: 0
      air: 0
      faces: 0
      changes: 1
      data_sd: 0
      variety: 0
      air_sd: 0
      data: 0
    
    # The interval at which plots are cleared (lower is faster)
    clear-interval-seconds: 10
    
    # Any plot older than this will be checked and possibly cleared
    days: 7
```
