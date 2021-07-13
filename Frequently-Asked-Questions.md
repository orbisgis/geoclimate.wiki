
**GeoClimate reports "java.lang.OutOfMemoryError: Java heap space"**

As the error message suggests, you have run out of memory on your GeoClimate instance. 
Increase it with the following arguments : 

```
java -Xmx1024m -jar geoclimate.jar -f myconfigFile.json
```
See https://docs.oracle.com/cd/E15523_01/web.1111/e13814/jvm_tuning.htm#PERFM160
