# Purpose

Plugin tests are the next level of tests after unit tests. They need an OSGi container. The plugin test plugin uses eclipse of course. It builds an eclipse distribution and installs the plugin to test, the plugin with the tests and all dependencies of them.
The plugin in with the tests is a fragement of the plugin to test, which acts as host bundle. This plugin works on the root project level.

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
    classpath "de.monkeyworks.buildmonkey:gradle.pde:0.4.4"
  }
}

apply plugin: 'de.monkeyworks.buildmonkey.pde.TestDefinitionPlugin'
```
or in the incubating script snippet notation:
```groovy
plugins {
  id "de.monkeyworks.buildmonkey.pde.TestDefinitionPlugin" version "0.4.4"
}
```
# Configuration

The configuration is similar to [[ManifestDependencyPlugin]]. It may be joind to one definition in the future. The
differences are an eclipse target platform, which contains the Eclipse and 3rd party dependencies and the definition of an Eclipse as base for the test environment.

```groovy
pluginTestBuild {

    //optional: eclipseSdkUrl=
    //optional: eclipseVersion=
    //optional: launcherVersion=

    targetDefinition = file('../Product-Platforms/hmi.commons.target/hmi.commons.target')
    
    mavenGroup = 'romijo'
    p2Group = 'eclipse'
    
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
* eclipseSdkUrl - URL to a repository with the eclipse sdk
* eclipseVersion - Eclipse version like '4.6.1'
* launcherVersion - the contained launcher version
* targetDefinition - file object pointing to the target platform
* mavenGroup - Group for OSGi artefacts origin contained in a P2 repository and transformed to a maven respository
* eclipseGroup - Maven group for the eclipse artifacts
* dependencyHandling - Closure with the artifact name as parameter. It should return a map or null. All entries are optional, the map may be empty, if no handling is necessary. 
   * groupId - maven group for the artefact, if it is null or an empty string, the default handling for the artefact is made
   * artifatcId - name of the artifact, if not defined, 'it' is the default value
   * version - version of the artifact, default is '+'


# Gradle tasks

There are three callable tasks defined. The first two are implicitly called from [[PluginTestPlugin]], the last one can be called in the clean phase, but must be connected to the clean task on demand.
## prepareTargetPlatform
This task prepares an P2 repository from the target platform and the given eclipse platform.
## installTargetPlatform
Converts the prepared P2 repository into a maven repository for using with gradle.
## uninstallTargetPlatform
Removes the target platform.

```groovy
clean.dependsOn uninstallTargetPlatform
...
gradle prepareTargetPlatform
gradle installTargetPlatform
gradle uninstallTargetPlatform
```