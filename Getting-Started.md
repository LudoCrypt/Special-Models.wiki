Welcome to the Special Models wiki! Here you can find all the information about Special Models and how to use it! First things first, lets get you installed with Special Models in the first place!
### Installation
Special Models is a Quilt library, so it is currently only compatible with Quilt and not Fabric.

In your build.gradle, add Jitpack, then special models.
```gradle
repositories {
    maven {
        url = 'https://jitpack.io'
    }
}

dependencies {
    modImplementation libs.ludocrypt.specialmodels
    include libs.ludocrypt.specialmodels
}
```
You must also go into your libs.versions.toml
```toml
[versions]
specialmodels = "1.3.3"

[libraries]
ludocrypt_specialmodels = { module = "com.github.LudoCrypt:Special-Models", version.ref = "specialmodels" }
```