## This guide is for PlotSquared versions <= 1.12.2
Custom commands:
 - In scripts folder create a file called start.js

``` javascript
// Add your commands to this list
var commands = ["mycommand"];

// Command registration:
for (var i in commands) {
    MainCommand.class.static.onCommand(PlotPlayer, "plot", "debugexec", "addcmd", commands[i] + ".js");
}
```

Then for each command, create a script: mycommand.js
``` javascript
// This command is registered from the start.js file which is run during startup
PlotPlayer.sendMessage("Hello World!");
```

Notable variables: `args`