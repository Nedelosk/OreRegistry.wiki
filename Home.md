# Welcome to the OR developer wiki!
Reference this wiki for overall direction, and use the JavaDocs in the API for details.

## Set up your Gradle build script

You can integrate and automatically download OR for your mod project using Gradle.  
Just add the following to your build script (`build.gradle`):  
```gradle
repositories {
  maven {
    // location of the maven that hosts OR files
    name = "Player maven"
    url = "http://maven.ic2.player.to/"
  }
  maven {
    // location of a maven mirror for OR files, as a fallback
    name = "ModMaven"
    url = "modmaven.k-4u.nl"
  }
}

dependencies {
  // compile against the OR API
  deobfCompile "mezz.jei:jei_${mc_version}:${or_version}:api"
  // at runtime, use the full OR jar
  runtime "mezz.jei:jei_${mc_version}:${or_version}"
}
```
>Note that this `repositories` section belongs outside the `buildscript` area, do not edit anything inside `buildscript`.

## Choose a Version

`${mc_version}` gets replaced by the current Minecraft version. (i.e. `1.11.2`)  
`${or_version}` gets replaced by the version of OR you want to use (i.e `1.0.0.5`)

For a list of available OR versions, see [CurseForge](https://minecraft.curseforge.com/projects/ore-registry/files) or [the maven listing](http://jenkins.ic2.player.to/job/OreRegistry/).

These properties can be set in a file named `gradle.properties`, placed in the same directory as your `build.gradle` file.

For this example, your `gradle.properties` would look like this:
```proerties
mc_version=1.10.2
or_version=1.0.0.5
```

## Rerun the Gradle Commands
e.g. `gradlew setupDecompWorkspace` or `gradlew eclipse`
Then refresh your project in your IDE.

## Examples of working build.gradle 

You can see the [Forestry build.gradle](https://github.com/ForestryMC/ForestryMC/blob/mc-1.11/build.gradle) for an example of this being used.