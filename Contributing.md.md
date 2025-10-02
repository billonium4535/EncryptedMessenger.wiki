# Contributing
To allow the project to run, some settings and variables need adding/changing.  
[How to run](Examples.md#3-how-to-run) is explained here.

## Android

### `/Android/app/build.gradle.kts`
In the file `build.gradle.kts`, you need to add the following `buildConfigField`'s to the `defaultConfig` under `android`. (Changing `PUT_VALUE_HERE` to your values):
```kotlin
buildConfigField("String", "SERVER_IP", "\"PUT_VALUE_HERE\"")
buildConfigField("int", "SERVER_PORT", "PUT_VALUE_HERE")
buildConfigField("String", "MESSAGE_PREFIX", "\"PUT_VALUE_HERE\"")
buildConfigField("String", "AAD_STR", "\"PUT_VALUE_HERE\"")
```

Next in `build.gradle.kts`, you need to enable the build feature `buildConfig` by adding the following in `android` after the `defaultConfig` field:
```kotlin
buildFeatures {
    buildConfig = true
}
```

---

## Windows

### `/Windows/Config/client_config.ini`
Create the file `client_config.ini` under `/Windows/Config/`.  
In the file, put the following code. (Changing `PUT_VALUE_HERE` to your values):

```ini
[DEFAULT]
IP_ADDRESS = PUT_VALUE_HERE
PORT = PUT_VALUE_HERE
ADDITIONAL_AUTHENTICATED_DATA = PUT_VALUE_HERE
MESSAGE_PREFIX = PUT_VALUE_HERE

[GUI]
TITLE = PUT_VALUE_HERE
```
