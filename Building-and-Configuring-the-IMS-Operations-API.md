## Building and Running the IMS Operations API

```
mvn install -Dmaven.test.skip=true
```

The IMS Operations API requires minimal configuration to run. The host and port are configured in the application.yml file, located in src/main/resources. The default port is 8081.

IMS Operations API uses Maven to build a runnable jar file. Simply run a Maven build on the project and specify your required goals. 

Once the jar is built, you can run it from the command line like any other runnable jar file:

<code>java -jar ims.jar</code>



