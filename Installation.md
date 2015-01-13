## Initial Setup:
- Download the files (download from plugin page)
- Extract the contents from the zip
- Put "PlotSquared.jar" into your "plugins" directory for the server
- Run the server once to generate the necessary files

## Database Configuration

### Database: SQLite
**Please remember you can only have SQLite or MySQL but not both**

- Navigate to "storage.yml"
- Configure the settings for your SQLite database by setting "sqlite.use" to "true"

### Database: MySQL
**Please remember you can only have MySQL or SQLite but not both**

- Navigate to "storage.yml"
- Configure the settings for your MySQL database
- See here if you have no idea what MySQL is.

## World Creation

(You will need any plot worlds to be using the PlotSquared generator)

### Step 1: Create Configs
To create the configuration 
- `/plot setup {world} {generator}`
- where {world} is the name of the world and {generator} is the generator you are using (Default PlotSquared)
(Of course you could still create the configuration manually if you really wanted to)

### Step 2: Create World
####Option 1: Creating a world with Multiverse:

/mv create normal -g PlotSquared
####Option 2: Creating a world with Multiworld:

/mw create PlotSquared
####Option 3: Editing the generator using Bukkit.yml:

- navigate to you bukkit.yml file (in the root folder)
- set the generator for the world under the "worlds"
e.g.

```YAML
worlds:
    <world name>:
      generator: PlotSquared
```

## Adding Road Schematics
#### TODO

## Example Config File
[Gist](https://gist.github.com/Uncleleech/a0eed30e1a724b98da74)