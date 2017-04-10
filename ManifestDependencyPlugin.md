# Purpose

The normal dependency resolution of gradle acts on the gradle scripts with the ```dependencies``` closure and the declared dependencies of this maven or ivy artefacts. In Eclipse/OSGi environments the dependencies are declared in the META-INF/MANIFEST.MF files. This plugin reads the manifest files and extracts the dependencies. Gradle can not resolve this artefacts against P2 repositories, so the plugin transforms the artefact description into a maven like format (group:artefact:version).

# Declaration

Using this plugin needs the following plugin declarations:
```groovy
buildscript {
  repositories {
    maven {
      url "https://plugins.gradle.org/m2/"
    }
  }
  dependencies {
    classpath "de.monkeyworks.buildmonkey:artifactoryupload:0.4.2"
  }
}

apply plugin: "de.monkeyworks.buildmonkey.ArtifactoryUploadPlugin"
```
or in the incubating script snippet notation:
```groovy
plugins {
  id "de.monkeyworks.buildmonkey.ManifestDependencyPlugin" version "0.4.2"
}
```
# Configuration

The configuration is very simple. There is a property for the maven group, marks maven artefact as OSGi bundle (see [[Tutorial Plugin]] and [[Architecture]]), second property is the group for all mavenized OSGi bundles. The last parameter is a list of project patterns. Dependencies matching one of this pattern are included as project dependency and are not resolved to a maven artefact. This mechanism may be improved and changed in the near future. 

```groovy
mavenDependencies {
    mavenGroup = 'buildmonkey'
    eclipseGroup = 'eclipse'
    addProjectPattern { 
        projectPattern  = 'buildmonkey.*'
        projectGroup    = 'buildmonkey'
    }
}
```
* mavenGroup - Group for OSGi artefacts origin contained in a P2 repository and transformed to a maven respository
* eclipseGroup - Maven group for the eclipse artifacts
* projectPattern - Regular expression for OSGi bundle names resolved as project in the same root project 
* projectGroup - Group name used for this bundles.

# Gradle tasks

There is only one task available from this plugin. 
## resolveManifestDependencies
It should run before any compile task runs.

```groovy
gradle resolveManifestDependencies
```