# Purpose

UI tests are the next level of tests after plugin tests. If an application is built, the QA want to see tests executed inside the built product ensuring the functionalities which are proposed. This plugin defines an application and a target platform with the additional features for the ui tests. This means ui tests should be also provided as features.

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
    classpath "de.monkeyworks.buildmonkey:gradle.pde:0.4.18"
  }
}

apply plugin: 'de.monkeyworks.buildmonkey.pde.UITestDefinitionPlugin'
```
or in the incubating script snippet notation:
```groovy
plugins {
  id "de.monkeyworks.buildmonkey.pde.UITestDefinitionPlugin" version "0.4.18"
}
```
# Configuration

The configuration is very short, because there is no need for any builds and resolving or whatever.

```groovy
pluginTestBuild {

    //optional: eclipseSdkUrl=
    //optional: eclipseVersion=

    applicationUrl = "url://to.my.product/"
    applicationName = 'MyApp_win32.zip'
    targetDefinition = file('path/to/my/fancy/targetplatform/my.fancy.target')
}
```
* eclipseSdkUrl - URL to a repository with the eclipse sdk
* eclipseVersion - Eclipse version like '4.6.1'
* applicationUrl - Path to the folder, where the application(s) are stored, this can be local or at network
* applicationName - File name to download/copy. It will be unpacked and used for each test plugin.
* targetDefinition - Target platform file with the ui tests and dependencies of them not part of the application


# Gradle tasks

There are two callable tasks defined. The first is implicitly called from [[UiTestPlugin]], the last one can be called in the clean phase, but must be connected to the clean task on demand.
## installTargetPlatform
Installs the given target platform into the given application.
## uninstallTargetPlatform
Removes the target platform.

```groovy
clean.dependsOn uninstallTargetPlatform
...
gradle installTargetPlatform
gradle uninstallTargetPlatform
```