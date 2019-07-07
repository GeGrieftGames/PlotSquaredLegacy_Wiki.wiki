## This guide is for PlotSquared versions <= 1.12.2
``` javascript
/*
* Script to find the furthest plot from origin in a world:
*  - /plot debugexec runasync furthest.js <plotworld>
*/

if (PS.isPlotWorld("%s0")) {
    plots=PS.getPlotAreaByString("l").getPlots();
    iter=plots.iterator();
    max=0;
    while(iter.hasNext()){
        plot=iter.next();
        if(t=Math.max(Math.abs(plot.id.x),Math.abs(plot.id.y))>max){
            max=t;
            maxPlot=plot
        }
    };
    PS.class.static.log(maxPlot);
}
else {
    PlotPlayer.sendMessage("Usage: /plot debugexec runasync furthest.js <plotworld>");
}
```