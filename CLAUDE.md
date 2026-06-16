# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

```bash
# Compile
mvn compile

# Run
mvn exec:java -Dexec.mainClass="org.example.Main"

# Build JAR
mvn package

# Run tests
mvn test

# Run a single test class
mvn test -Dtest=ClassName

# Clean
mvn clean
```

## Project

- Java 17, Maven, group `org.example`, artifact `sandbox`
- Entry point: `src/main/java/org/example/Main.java`
- No external dependencies currently defined in `pom.xml`
