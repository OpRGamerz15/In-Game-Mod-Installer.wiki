# Project Structure

The IGMI source repository is organized into separate areas for source code, resources, configuration, and build files.

A typical structure may look like:

```text
IGMI/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── client/
├── gradle/
├── build.gradle
├── gradle.properties
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

The exact structure may change as IGMI develops.

## Main Areas

### `src`

Contains the source code and resources.

### `gradle`

Contains Gradle-related configuration.

### `build.gradle`

Defines project build configuration and dependencies.

### `gradle.properties`

Contains project and build properties.

### `README.md`

Provides an overview of the project.
