GeoClimate library uses a set of dependencies to run its algorithms. A GeoClimate package containing all these dependencies is compiled and publish after every change on the code source on our Jenkins build. 

Go to [GeoClimate releases page](https://github.com/orbisgis/geoclimate/releases) to download the last jar package.
This version is ready to run the command line interface.

If you use GeoClimate with GroovyConsole take care to set the good repository and the correct GeoClimate version.


```groovy
@GrabResolver(name='orbisgis', root='https://oss.sonatype.org/content/repositories/snapshots')
@Grab(group='org.orbisgis.geoclimate', module='geoclimate', version='0.0.2-SNAPSHOT')
```
