## This guide is for PlotSquared versions <= 1.12.2
Download: https://gist.github.com/boy0001/9f38fc648d9a8101c9beb9d2148d669c

```javascript
/*
This script will fix all signs in the world.
*/
var plots = PS.sortPlotsByTemp(PS.getPlots());
for (var i = 0; i < plots.size(); i++) {
    var plot = plots.get(i);
    if (plot.isBasePlot()) {
        plot.setSign();
        PS.class.static.log('&cSetting sign for: ' + plot);
    }
    java.lang.Thread.sleep(10);
}
```