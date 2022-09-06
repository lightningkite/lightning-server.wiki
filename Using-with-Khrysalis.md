The standard configuration for a project that uses Khrysalis and Lightning Server together looks like this:

- `shared` - Gradle subproject - The models and logic that are shared between the client and server.  Will depend on the Lightning Server Shared module.
- `android` - Gradle subproject - The Android app.  Will depend on the Lightning Server Client module.
- `server` - Gradle subproject - The server itself.  Will depend on multiple server modules from Lightning Server.
- `ios` - An iOS Cocoapods project.  Depends on the iOS pod inside Lightning Server.
- `web` - An NPM/Webpack/Typescript project.  Depends on the NPM package inside Lightning Server.