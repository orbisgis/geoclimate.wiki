
**GeoClimate reports "java.lang.OutOfMemoryError: Java heap space"**

As the error message suggests, you have run out of memory on your GeoClimate instance. 
Increase it with the following arguments : 

```
java -Xmx1024m -jar geoclimate.jar -f myconfigFile.json
```
See https://docs.oracle.com/cd/E15523_01/web.1111/e13814/jvm_tuning.htm#PERFM160



**How to use GeoClimate with proxy configuration** 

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
