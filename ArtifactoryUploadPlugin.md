# Purpose
There are many plugins helping uploading maven artefacts to an maven compatible repository. The BuildMonkey plugins creating often complete repositories in Maven structure or as P2 repository. Uploading them can be a very difficult act. With this plugin it is very easy to deploy complex folder structures to an Artifactory server.
# Configuration

# Gradle tasks
The plugin provides 2 task, but `extractArtifactoryTooling` is only used as preparation tasks for the main task. Because there is no need to configure this task or call it explicitely, there will be just a description of the `artifactoryUpload` task.
## artifactoryUpload
This task can not be called directly. For each artifactoryUpload configuration there will be created a task with a sequence number. So the right call is
```groovy
gradle artifactoryUpload_0
gradle artifactoryUpload_n
```
