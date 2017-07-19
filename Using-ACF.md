# Using ACF - Annotation Command Framework

## Build Tool Setup
See [Maven](Maven-Setup), [Gradle](Gradle-Setup), or you can find artifacts here:

Or manual: https://repo.aikar.co/nexus/content/groups/aikar/co/aikar/

## Getting a Command Manager
This part is platform specific. Use the command manager that represents your platform.

```java
BukkitCommandManager manager = new BukkitCommandManager(yourBukkitPlugin);
```

## Registering a command
First you need to create a class that extends `BaseCommand`, then register that command with the manager
```java
manager.registerCommand(new MyCommand());
```

If you need your plugin instance, pass it to your commands constructor like so

```java
manager.registerCommand(new MyCommand(myPlugin));
```

## Registering Command Completion Handlers
Special [Completion Handlers](Completion-Handlers) are prefixed @ like @foo

To register your own custom ones, one would do
```java
manager.getCommandCompletions().registerCompletion("foo", c -> {
   return ImmutableList.of("some", "custom", "completion");
});
```

## Registering Command Context Handlers
[Command Context](Command-Contexts) Handlers are able to resolve input to custom Java objects.

To register your own custom ones, one would do
```java
manager.getCommandContexts().registerContext(Foo.class, c -> {
   return /* stuff */;
});
```
See [CommandExecutionContext](https://github.com/aikar/commands/blob/master/core/src/main/java/co/aikar/commands/CommandExecutionContext.java) for information on what methods are available for (c)
See [CommandContexts](https://github.com/aikar/commands/blob/master/core/src/main/java/co/aikar/commands/CommandContexts.java) and [BukkitCommandContexts](https://github.com/aikar/commands/blob/master/bukkit/src/main/java/co/aikar/commands/BukkitCommandContexts.java) for examples.

You may also use `registerIssuerAwareContext` instead to tell ACF that this resolver is able to resolve without consuming input, by understanding the context of the issuer of the command (such as World, Location, Etc)

A non issuer aware resolver must consume input. Issuer Aware may optionally consume input if supplied, and fallback to context if not.

If you want an Issuer Only resolver, one that always resolves based on Issuer and never consumes input, you may use `registerIssuerOnlyContext`