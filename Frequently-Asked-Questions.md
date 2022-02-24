
### GeoClimate reports "java.lang.OutOfMemoryError: Java heap space"

As the error message suggests, you have run out of memory on your GeoClimate instance. 
Increase it with the following arguments : 

```
java -Xmx1024m -jar geoclimate.jar -f myconfigFile.json
```
See https://docs.oracle.com/cd/E15523_01/web.1111/e13814/jvm_tuning.htm#PERFM160

### How to increase the size of the data downloaded from OSM ?
In the "input" section of your configuration file, you need to add the "timeout", "maxsize" and "area" keywords and the corresponding value of your choice:
```json 
"input" : [
                        "locations" : ["Pont-de-Veyle"],
                        "timeout" : 900,
                        "maxsize":1073741824,
                        "area": 1000
]
```
For more information about "timeout" and "maxsize" keywords, have a look [here](https://github.com/orbisgis/geoclimate/pull/680) and for "area" look [here](https://github.com/orbisgis/geoclimate/pull/667).

### How to use GeoClimate with proxy configuration ?

Depending on networking environments, particularly corporate ones, you must have to deal with proxy configuration.

If you run Geoclimate with a Groovy script, tune the proxy just like that

```java
System.getProperties().put("proxySet", true);
System.getProperties().put("proxyHost", "proxyUrl");
System.getProperties().put("proxyPort", "proxyPort");
```
If you use the Geoclimate CLI try this :

```java
java -Djava.net.useSystemProxies=true -Dhttp.proxyHost=10.10.10.10 -Dhttp.proxyPort=8080  -jar  Geoclimate.jar -f osm_geoclimate.json
```
if nothing works, please contact your system administrator ;-)

### Groovy version issue

Using the groovyConsole, you may meet this error:
> Exception thrown
groovy.lang.GroovyRuntimeException: Conflicting module versions. Module [groovy-sql is loaded in version 3.0.9 and you are trying to load version 3.0.7

What groovy tries to tell you is that you should use groovy 3.0.7. To solve that we recommend:
1. Download sdk
2. display the list of groovy installed versions:
> sdk list groovy
3. if the default one is not the one you want, you need to do:
> sdk default groovy 3.0.7 (for example)
4. if this version is not install you will have to install it:
> sdk install groovy 3.0.7

If you want to install a version not directly dowloadable (for example 3.0.0-rc-2):
http://apache.crihan.fr/dist/groovy/3.0.0-rc-2/sources/apache-groovy-src-3.0.0-rc-2.zip

Then in a terminal, you point the folder where you have unzip your groovy version and you give him an alias (e.g. 3.0.0-rc-2SNAP):
sdk install groovy 3.0.0-rc-2SNAP /home/decide/Software/groovy-3.0.0-rc-2