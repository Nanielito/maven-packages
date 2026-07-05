# maven-packages

Maven package namespace for Java artifacts published under the `com.nan`
group ID.

This repository works as the package container for my Java projects. Any
library, module, or reusable artifact that belongs to the `com.nan` namespace
can be published here and then consumed from other projects through a single
Maven repository configuration.

## Purpose

- Keep all `com.nan` Java artifacts in one package namespace.
- Reuse my own libraries across projects without copying `.jar` files manually.
- Allow other people or projects to consume my libraries with a single Maven
  repository credential.
- Keep package versions and generated Maven metadata versioned with Git.
- Provide a simple publication target for artifacts that are not published to
  Maven Central.

## Namespace

All packages in this repository should use:

```text
groupId: com.nan
```

Artifact coordinates should follow Maven's standard format:

```text
com.nan:artifact-id:version
```

Example:

```text
com.nan:utils:1.0.0
```

## Expected Structure

Maven stores artifacts using the standard path layout derived from the package
coordinates:

```text
com/nan/artifact-id/version/artifact-id-version.jar
com/nan/artifact-id/version/artifact-id-version.pom
```

For example, `com.nan:utils:1.0.0` would be stored as:

```text
com/nan/utils/1.0.0/utils-1.0.0.jar
com/nan/utils/1.0.0/utils-1.0.0.pom
```

## Publishing an Artifact

From the Java project that builds the package, publish the generated artifact to
this Maven repository:

```bash
mvn deploy:deploy-file \
  -DgroupId=com.nan \
  -DartifactId=utils \
  -Dversion=1.0.0 \
  -Dpackaging=jar \
  -Dfile=target/utils-1.0.0.jar \
  -Durl=https://maven.pkg.github.com/nanielito/maven-packages \
  -DrepositoryId=maven-packages
```

After publishing, review and commit the generated Maven files:

```bash
git status
git add .
git commit -m "Publish com.nan:utils:1.0.0"
```

## Consuming Packages

Projects that need to use these libraries only need to configure this Maven
repository once.

```xml
<repositories>
  <repository>
    <id>maven-packages</id>
    <url>https://maven.pkg.github.com/nanielito/maven-packages</url>
  </repository>
</repositories>
```

Then dependencies can be declared normally:

```xml
<dependencies>
  <dependency>
    <groupId>com.nan</groupId>
    <artifactId>utils</artifactId>
    <version>1.0.0</version>
  </dependency>
</dependencies>
```

Because all `com.nan` artifacts are published under the same GitHub Packages
repository, consumers can authenticate once and download any dependency stored
in this namespace.

## Gradle Example

Gradle projects can consume packages from this repository by adding the Maven
repository URL once:

```kotlin
repositories {
    mavenCentral()
    maven {
        name = "maven-packages"
        url = uri("https://maven.pkg.github.com/nanielito/maven-packages")
    }
}

dependencies {
    implementation("com.nan:utils:1.0.0")
}
```

To publish a Gradle library to this repository, configure `maven-publish`:

```kotlin
plugins {
    `java-library`
    `maven-publish`
}

group = "com.nan"
version = "1.0.0"

publishing {
    publications {
        create<MavenPublication>("mavenJava") {
            from(components["java"])
            artifactId = "utils"
        }
    }

    repositories {
        maven {
            name = "maven-packages"
            url = uri("https://maven.pkg.github.com/nanielito/maven-packages")
        }
    }
}
```

Then publish with:

```bash
./gradlew publish
```

## Authentication

GitHub Packages requires credentials for publishing and, depending on package
visibility, for downloading packages.

For Maven, use the same repository ID in `settings.xml`:

```xml
<servers>
  <server>
    <id>maven-packages</id>
    <username>GITHUB_USERNAME</username>
    <password>GITHUB_TOKEN</password>
  </server>
</servers>
```

For Gradle, credentials can be read from `gradle.properties` or environment
variables:

```kotlin
repositories {
    maven {
        name = "maven-packages"
        url = uri("https://maven.pkg.github.com/nanielito/maven-packages")
        credentials {
            username = providers.gradleProperty("gpr.user")
                .orElse(providers.environmentVariable("GITHUB_ACTOR"))
                .orNull
            password = providers.gradleProperty("gpr.token")
                .orElse(providers.environmentVariable("GITHUB_TOKEN"))
                .orNull
        }
    }
}
```

## Best Practices

- Publish immutable versions: if the code changes, publish a new version.
- Use semantic versioning when possible (`MAJOR.MINOR.PATCH`).
- Keep every artifact under the `com.nan` group ID.
- Commit each publication with the full Maven coordinates in the message.
- Do not manually edit generated Maven artifacts unless strictly necessary.
- Keep temporary build output such as `target/` out of this repository.
