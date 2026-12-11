# NugetScraper Demo

A Java application built with Gradle that runs the [NugetScraper demo][].

## Run

Requires JDK 21. The Gradle Wrapper downloads the configured Gradle
distribution the first time you run the application.

```sh
./gradlew run --args="Microsoft"
```

The demo fetches the NuGet profile for the specified organization and prints
each package's title and total download count.

## GitHub Codespaces

Click the badge below to create a Codespace for this repository:

[![Open in GitHub Codespaces][]][Demo in GitHub Codespaces]

The Dev Container installs the Java development environment and builds the
project after creation. When VS Code opens the project, it automatically runs
the `Run NugetScraper demo` task in the integrated terminal.

The Dev Container installs the Java language support extension. The Java
extension pack is intentionally omitted because its Test Runner extension can
prompt to reload VS Code while its Java language support dependency is loading.
If you already have a Codespace, pull these changes and rebuild its container.
The previous extension pack may have left `Test Runner for Java` installed;
uninstall it from the Extensions view if the prompt persists.

[NugetScraper demo]:
  https://github.com/maroontress/NugetScraper/blob/main/src/test/java/com/example/Demo.java
[Open in GitHub Codespaces]:
  https://github.com/codespaces/badge.svg
[Demo in GitHub Codespaces]:
  https://codespaces.new/maroontress/NugetScraperDemo?quickstart=1
