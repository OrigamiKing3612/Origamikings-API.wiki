# Welcome to the Origamikings-API wiki!

## How to use the API/Library
### Add this to your `gradle.properties`
The `version_id` is found on [Modrinth](https://modrinth.com/mod/origamikings-api/versions)
```gradle
origamikings_api=(version_id)
```
### Add this to your `build.gradle`
 ```gradle
 repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
dependencies {
    modImplementation "maven.modrinth:P3sjMa3U:${origamikings_api}"
}
 ```
