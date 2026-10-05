# Building IGMI

This page is for developers who want to build IGMI from source.

## Requirements

You generally need:

* Git
* Java version required by the target Minecraft version
* A Java IDE or code editor
* Internet access for dependency downloads

## Clone the Repository

Clone the official IGMI repository and open the project in your preferred development environment.

## Build

Use the Gradle wrapper included with the project.

Typical commands are:

```bash
./gradlew build
```

On Windows:

```powershell
.\gradlew.bat build
```

The generated build files are normally placed inside:

```text
build/libs/
```

Always follow the repository's current build instructions if they differ.
