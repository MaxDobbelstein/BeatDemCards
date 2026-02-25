# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

BeatDemCards is a 2D card-battle desktop game built with **libGDX 1.6.0** (Java). It uses **Gradle 2.4** via the Gradle wrapper. There are two subprojects: `core` (game logic) and `desktop` (LWJGL launcher).

### JDK requirement

Gradle 2.4 is incompatible with modern JDKs. **JDK 8 is required**. Always set:

```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

### Build & Run

- **Build:** `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 ./gradlew desktop:classes`
- **Distributable JAR:** `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 ./gradlew desktop:dist`
- **Run (headless with Xvfb):**
  ```
  Xvfb :99 -screen 0 1024x768x24 &
  export DISPLAY=:99
  JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 ./gradlew desktop:run
  ```

### Known caveats

- **Gradle wrapper URL**: The original `gradle-wrapper.properties` uses `http://` which may fail on strict networks. It has been changed to `https://`.
- **No audio in headless mode**: LWJGL's OpenAL initialization throws `Could not locate OpenAL library` in headless/containerized environments. This exception is caught by libGDX and the game continues without audio — this is non-blocking.
- **ALSA warnings**: Expect ALSA "cannot find card" warnings in headless environments. These are harmless.
- **No tests**: The project has no automated test suite. Validation is done by building and running the game.
- **No lint**: There is no separate lint configuration. The Gradle `compileJava` task performs basic compilation checks.
- **Source compatibility 1.6**: The project targets Java 1.6 source compatibility. JDK 8 handles this with a warning about the bootstrap class path.
