# Adding to Gradle

Mine Tags is built on Architectury, so it was designed to be used in architectury mods.

## For Architectury Mods
add this to your root build.gradle
```gradle
allprojects {
    repositories {
        maven {
            url = "http://maven.withertech.com/repository/withertech/"
            allowInsecureProtocol = true
        }
    }
}

```
add this to your forge build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_tags-forge:1.0.1"
}
```
add this to your fabric build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_tags-fabric:1.0.1"
}
```
add this to your common build.gradle
```gradle
dependencies {
    modImplementation "com.withertech:mine_tags:1.0.1"
}
```
## For Fabric Only Mods
add this to your build.gradle
```gradle
repositories {
    maven { url "https://maven.architectury.dev/" }
    maven {
        url = "http://maven.withertech.com/repository/withertech/"
        allowInsecureProtocol = true
    }
}
dependencies {
    modImplementation "com.withertech:mine_tags-fabric:1.0.1"
}
```
## For Forge Only Mods
there really is no point in using this if you only support forge because Mine Tags for forge just wraps the forge tags and on forge you can just use the forge tags and it will work