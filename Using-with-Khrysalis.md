The standard configuration for a project that uses Khrysalis and Lightning Server together looks like this:

- `shared` - Gradle subproject - The models and logic that are shared between the client and server.  Will depend on the Lightning Server Shared module.
- `android` - Gradle subproject - The Android app.  Will depend on the Lightning Server Client module.
- `server` - Gradle subproject - The server itself.  Will depend on multiple server modules from Lightning Server.
- `ios` - An iOS Cocoapods project.  Depends on the iOS pod inside Lightning Server.
- `web` - An NPM/Webpack/Typescript project for the browser.  Depends on the NPM package inside Lightning Server.

## Shared

The shared module will need dependencies like so:

```kotlin
plugins {
    // ... other plugins here
    id("com.google.devtools.ksp")
}
val lightningServerVersion: String by project
dependencies {
    // ... other dependencies here, including standard Khrysalis dependencies

    // This adds the model processor, which generates helper functions for conveniently writing conditions and modifications for models.
    ksp("com.lightningkite.lightningserver:processor:$lightningServerVersion")

    // This module contains the common models for Lightning Server, such as `Condition`, `Modification`, `SortPart`, and more
    api("com.lightningkite.lightningserver:shared:$lightningServerVersion")

    // This adds translational equivalents for the above module so that this module can be transpiled to Swift and TypeScript
    equivalents("com.lightningkite.lightningserver:shared:$lightningServerVersion:equivalents")
}

```

## Android

```kotlin
dependencies {
    // ... other dependencies here, including standard Khrysalis dependencies
    
    // Makes the Android module depend on our shared module
    api(project(":shared"))

    // Don't forget to depend on that project's translation data as well!
    equivalents(project(":shared", "equivalents"))
}
```

## Double Translation

You'll want to the translations for both the `shared` module and the `android` module to go into the iOS and Web projects.  You can do so like this:

```kotlin
// shared/build.gradle.kts
khrysalis {
    iosSourceFolder = rootDir.resolve("ios/src/shared") // Point to a subfolder in the app's source code
    webSourceFolder = rootDir.resolve("web/src/shared")
}
// android/build.gradle.kts
khrysalis {
    iosSourceFolder = rootDir.resolve("ios/src/app") // Point to a different subfolder in the app's source code
    webSourceFolder = rootDir.resolve("web/src/app")
}
```

## Server

The server simply needs to depend on the shared module.

```kotlin
dependencies { 
    // ...
    api(project(":shared"))
}

## Generating Documentation

If you use the meta endpoints (`ServerPath.metaEndpoints()`), you can visit that path and download the generated API from the documentation page directly.

Alternatively, you can use the function `Documentable.kotlinSdkLocal()` to dump the SDK directly into your project.