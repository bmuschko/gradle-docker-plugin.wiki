# Examples
#### Table of Contents
* Building A Docker Image from a Dockerfile with multiple tags


## Building A Docker Image from a Dockerfile with multiple tags
1. In the build.gradle file import the DockerBuildImage class and add the buildscript dependency on the plugin
```groovy
import com.bmuschko.gradle.docker.tasks.image.DockerBuildImage

buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath('com.bmuschko:gradle-docker-plugin:3.0.8')
    }
}
```

2. Apply the plugin.
```groovy
apply plugin: 'com.bmuschko.docker-remote-api'
```

4. Write a Dockerfile. I use fabric8's Java container here.
```
FROM fabric8/java-alpine-openjdk8-jdk:1.2.6
MAINTAINER John Doe<John@doe.com>

ENV JAVA_APP_JAR my_jar.jar
ENV AB_OFF true

EXPOSE 8080

COPY build/libs/*.jar /deployments/my_jar.jar
```

3. Write a DockerBuildImage task. Put all tags in the array for the tags property of the createDockerImage task.
```groovy
task createDockerImage(type: DockerBuildImage) {
    inputDir = file('.')
    tags = ['myrepo/myimagename', 'someotherrepo/someothername']
}
```