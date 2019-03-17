_This repository is updated manually when a new job is promoted to a release. This repository won't be updated for development builds._

Maven Repo:
```xml
<repositories>
    <repository>
        <id>incendo-repo</id>
        <url>https://incendo.org/mvn/</url>
    </repository>
</repositories>
```

API Dependency:
```xml
<dependency>
    <groupId>com.github.intellectualsites.plotsquared</groupId>
    <artifactId>PlotSquared</artifactId>
    <version>4</version>
</dependency>
```

Bukkit API Dependency:
```xml
<dependency>
    <groupId>com.github.intellectualsites.plotsquared</groupId>
    <artifactId>PlotSquared</artifactId>
    <classifier>Bukkit</classifier>
    <version>4</version>
</dependency>
```

**JavaDocs:**\
API JavaDoc: <https://incendo.org/javadoc/plotsquared/core>\
Bukkit API JavaDoc: <https://incendo.org/javadoc/plotsquared/bukkit>