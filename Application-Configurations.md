There are two application properties files provided, `applications-default.properties` and `application.properties`. For example, under /etc/rpki-validator-3:

```
-r--r--r--. 1 root root 4756 Jul  8 11:47 application-defaults.properties
-rw-r--r--. 1 root root 3292 Jul 20 08:51 application.properties
```

The first file provides defaults, that will be overwritten whenever there is upgrade of installation, in case we provide new configuration variables. Meanwhile changes on the second file, which is meant for user configuration will be preserved.