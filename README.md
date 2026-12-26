# Time Tracker

**Java 8 · Spring · Maven**

A time-tracking application organized as a multi-module Maven build. The [parent POM](pom.xml) sets the Java target and shared build rules.

| Module | Purpose |
| --- | --- |
| [core](core/) | Application logic and Spring-based tests |
| [web](web/) | Web application packaged as a WAR |

## Build and test

Use a Java 8 development environment and Maven. Run these commands from the directory containing the parent POM.

```sh
mvn test
mvn package
```

The web archive is built under `web/target/`. See the [web module configuration](web/pom.xml) for packaging details.
