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
    classpath "de.monkeyworks.buildmonkey:gradle.dependency:0.4.11"
  }
}

apply plugin: "de.monkeyworks.buildmonkey.ManifestDependencyPlugin"
```
or in the incubating script snippet notation:
```groovy
plugins {
  id "de.monkeyworks.buildmonkey.ManifestDependencyPlugin" version "0.4.11"
}
```
# Configuration

The configuration is very simple. There is a property for the maven group, marks maven artefact as OSGi bundle (see [[Tutorial Plugin]] and [[Architecture]]), second property is the group for all mavenized OSGi bundles. The last parameter is a function for the dependency resolution.

```groovy
manifestDependencies {
    mavenGroup = 'buildmonkey'
    eclipseGroup = 'eclipse'

    dependencyHandling {
        def ids = [:]
        // if artifactId needs special handling, fill the map with groupID, artifactID, version like:
        if(it.matches("de\\.monkeyworks(\\..*)")) {
            ids['groupId'] = 'de.monkeyworks.buildMonkey'
            ids['version'] = project.version
        }
        // or redirect complete dependency:
        else if (it.equals('org.junit') || it.equals('junit')) {
            ids['groupId'] = 'junit'
            ids['artifactId'] = 'junit'
            ids['version'] = '4.+'
        }
        return ids
    }
}
```
* mavenGroup - Group for OSGi artefacts origin contained in a P2 repository and transformed to a maven respository
* eclipseGroup - Maven group for the eclipse artifacts
* dependencyHandling - Closure with the artifact name as parameter. It should return a map or null. All entries are optional, the map may be empty, if no handling is necessary. 
   * groupId - maven group for the artefact, if it is null or an empty string, the default handling for the artefact is made
   * artifatcId - name of the artifact, if not defined, 'it' is the default value
   * version - version of the artifact, default is '+'


# Gradle tasks

There is only one task available from this plugin. 
## resolveManifestDependencies
It should run before any compile task runs.

```groovy
gradle resolveManifestDependencies
```