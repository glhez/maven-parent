# Project Settings ![Build](https://github.com/glhez/maven-parent/workflows/Build/badge.svg)

This repository contains project settings for my personal project (as found in the other repositories).

## Maven

The root project can be used to define common properties such as:

- dependencies
- plugins
- default configuration for some known plugins
- Java 21 / 25 configuration

## Site

A site can be produced: `mvn site site:stage`

However, the project must first be packaged in a separate step.

## Generating a new version

### Setup

New version are manually created (no automated step, even if attempt were made as in `v29` with [GitHub Actions and Maven releases][4]):

1. Create a GPG key if needed: see [Managing commit signature verification][3]
2. Configure your maven settings:
   1. The `publish.directory.releases` must be a local directory, and use the `file://` URI pattern.
   2. The `gpg.keyname` and `gpg.passphraseServerId` must be defined.

This should give this `settings.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>glhez-maven-parent</id>
      <properties>
        <publish.directory>file:///e:/git/github/glhez-maven-repository</publish.directory>
        <publish.directory.releases>${publish.directory}/releases</publish.directory.releases>
        <publish.directory.site>${publish.directory}/site</publish.directory.site>
      </properties>
    </profile>
    <profile>
      <id>gpg-github</id>
      <properties>
        <gpg.keyname>YOUR_KEY</gpg.keyname>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>project-settings</activeProfile>
    <activeProfile>gpg-github</activeProfile>
  </activeProfiles>
</settings>
```

The maven-gpg-plugin must be configured with the following, otherwise the passphrase will be ignored:

```xml
<gpgArguments>
  <arg>--pinentry-mode</arg>
  <arg>loopback</arg>
</gpgArguments>`
```

**Preparation**

Simply invoke `./mvnw release:prepare release:perform` and pick up a new version.

## Child project

Each project must define the following repositories:

- Plugin dependencies are fetched using `pluginRepository` rather than `repository`.
- Project should build without configuring further settings.

```xml
      <repositories>
        <repository>
          <id>glhez-m2-repo-releases</id>
          <url>https://glhez.github.io/maven-repository/releases</url>
        </repository>
      </repositories>

      <pluginRepositories>
        <pluginRepository>
          <id>glhez-m2-repo-releases</id>
          <url>https://glhez.github.io/maven-repository/releases</url>
        </pluginRepository>
      </pluginRepositories>
```

[3]: https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/managing-commit-signature-verification
[4]: https://blog.frankel.ch/github-actions-maven-releases/

