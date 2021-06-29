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
