# Client in C
Si parte dal client di [Paho](https://www.eclipse.org/paho/clients/c/)
```sh
$ git clone http://git.eclipse.org/gitroot/paho/org.eclipse.paho.mqtt.c.git
$ cd org.eclipse.paho.mqtt.c.git
```
Il client Paho C ha  4 shared libraries:

 * libpaho-mqtt3a.so - asynchronous
 * libpaho-mqtt3as.so - asynchronous with SSL
 * libpaho-mqtt3c.so - "classic" / synchronous
 * libpaho-mqtt3cs.so - "classic" / synchronous with SSL

Usiamo la terza cioe' `libpaho-mqtt3c.so`
Il nome del progetto e' quindi `paho-mqtt` (vedi [Derelict](Derelict)):

```
+ DerelictPahoMqtt
   + src
      + derelict
         + paho-mqtt
             *.d
```

I moduli hanno nome:

```D
module derelict.paho-mqtt.<name>;
```

La libreria generata e'
```
libderelict-paho-mqtt.a
```


