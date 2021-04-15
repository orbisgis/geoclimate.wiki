GeoClimate library uses a set of dependencies to run its algorithms. 

# Download Geoclimate for Command Line Interface (CLI) method 

A GeoClimate package is compiled and publish after every change on the code source on our Jenkins build. 

Go to [geoclimate-1.0.0-SNAPSHOT-jar-with-dependencies](http://jenkins.orbisgis.org/job/geoclimate-with-dependencies/lastSuccessfulBuild/artifact/geoclimate/target/geoclimate-1.0.0-SNAPSHOT-jar-with-dependencies.jar) to download it.
This version contains all libraries and it's ready to run the command line interface.

# Integrate Geoclimate in your libraries

For advanced users or developers, GeoClimate and its dependencies can be grabbed from our [Nexus repository](https://nexus.orbisgis.org) using Maven.

Set in your pom the following information

```xml
<dependencies>
<dependency>
  <groupId>org.orbisgis.orbisprocess</groupId>
  <artifactId>geoclimate</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency
</dependencies>

<repositories>
        <repository>
            <id>orbisgis-release</id>
            <url>http://nexus.orbisgis.org/repository/orbisgis-release</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
            <releases>
                <enabled>true</enabled>
            </releases>
        </repository>
        <repository>
            <id>orbisgis-snapshot</id>
            <url>http://nexus.orbisgis.org/repository/orbisgis-snapshot</url>
            <snapshots>
                <enabled>true</enabled>
                <updatePolicy>always</updatePolicy>
            </snapshots>
            <releases>
                <enabled>false</enabled>
            </releases>
        </repository>
</repositories>
```
