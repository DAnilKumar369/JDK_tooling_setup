# JDK Tooling Setup

A minimal Maven Java project that prints a greeting.

## Requirements
- JDK 17+ (match the version in pom.xml)
- Maven 3.9+ (or use IntelliJ's bundled Maven)

## How to run
### In IntelliJ
Open the project, then click the green Run icon next to `main` in `Main.java`.

### From the command line
    mvn compile exec:java -Dexec.mainClass=Main

## Project structure
- `src/main/java/Main.java`: entry point
- `pom.xml`: Maven build config
