# Using ACF - Annotation Command Framework

## Build Tool Setup
See [Maven](Maven-Setup), [Gradle](Gradle-Setup), or you can find artifacts here:

Or manual: https://repo.aikar.co/nexus/content/groups/aikar/co/aikar/

## Getting a Command Manager
This part is platform specific. Use the command manager that represents your platform.

Bukkit:
```java
BukkitCommandManager manager = new BukkitCommandManager(yourBukkitPlugin);
```
Bungee:
```java
BungeeCommandManager manager = new BungeeCommandManager(yourBungeePlugin);
```
Sponge:
```java
SpongeCommandManager manager = new SpongeCommandManager(yourSpongePlugin);
```

## Registering a command
First you need to create a class that extends `BaseCommand`, then register that command with the manager
```java
manager.registerCommand(new MyCommand());
```

If you need your plugin instance, pass it to your commands constructor like so (this is called dependency injection if you are not aware)

```java
manager.registerCommand(new MyCommand(myPlugin));
```

See [Wiki Home](./) for links to the other guides, but here is some important ones:

* [Command Contexts](Command-Contexts)
* [Command Completions](Command-Completions)
* [Locales / I18N](Locales)