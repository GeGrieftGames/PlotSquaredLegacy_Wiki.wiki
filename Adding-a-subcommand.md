Registering a sub command will have it show up when a user types in
**/plot help <category>** - where category is the category of your command

=== Adding a command
The following is an example 


`public static class TestCommand extends SubCommand {`
        `public TestCommand() {`
                `super("test", "plot.test", "Test Command", "test", "t", CommandCategory.ACTIONS, true);`
                `// "test" - the name of the command`
                `// "plot.test" - permission node required to use`
                `// "Test command" - command description`
                `// "test" - main alias`
                `// "t" - second alias`
                `// CommandCategory.ACTIONS - command category`
                `// true - if the command can only be executed by a player`
                
                `// If the last argument is false you will need to `
                `// accept null player arguments (console)`
        `}`

        `// What happens when the command is executed:`
        `@Override`
        `public boolean execute(Player plr, String ... args) {`
                `if(!PlayerFunctions.isInPlot(plr)) {`
                        `sendMessage(plr,  C.NOT_IN_PLOT);`
                        `return true;`
                `}`
                `Plot plot = PlayerFunctions.getCurrentPlot(plr);`
                `PlayerFunctions.sendMessage(plr, "You are in plot " + plot.getId().toString());`
                `return true;`
        `}`
`}`


=== Registering a command class
Do this in your main class on startup.
`MainCommand.subCommands.add(new DoneCommand());`