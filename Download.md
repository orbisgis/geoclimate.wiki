GeoClimate library uses a set of dependencies to run its algorithms. A GeoClimate package containing all these dependencies is compiled and published after every change on the source code on our Jenkins build. 

Go to [GeoClimate releases page](https://github.com/orbisgis/geoclimate/releases) to download the last stable jar package.
This version is ready to run the command line interface. Note that if you want to use the last unstable jar package, you can get the [snapshot version](https://nightly.link/orbisgis/geoclimate/workflows/CI_snapshot/master/geoclimate-0.0.2-SNAPSHOT.zip).

If you use GeoClimate with GroovyConsole take care to set the good repository and the correct GeoClimate version.
```groovy
@GrabResolver(name='orbisgis', root='https://oss.sonatype.org/content/repositories/snapshots')
@Grab(group='org.orbisgis.geoclimate', module='geoclimate', version='0.0.2-SNAPSHOT')
```
**WARNING: adapt the version to the version of your choice**