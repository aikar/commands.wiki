### Gradle
First you will need to add the repositories (you should already have Spigot) and the dependency to your build.gradle.
You will also need to shadow the library into your plugin jar.
```gradle
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath "com.github.jengelman.gradle.plugins:shadow:1.2.4"
    }
}
apply plugin: "com.github.johnrengelman.shadow"

repositories {
    maven {
        url = "http://ci.emc.gs/nexus/content/groups/aikar/"
    }
    maven {
        url = "https://hub.spigotmc.org/nexus/content/groups/public/"
    }
}

dependencies {
    compile "co.aikar.commands:acf:[ACF VERSION]"
}

shadowJar {
   relocate 'co.aikar.commands', '[YOUR PLUGIN PACKAGE].acf'
}

build.dependsOn shadowJar
```
Replace [ACF VERSION] with the latest version found on the [ACF Repo](../)

Replace [YOUR PLUGIN PACKAGE] with a package to your plugin so that ACF is relocated to it.