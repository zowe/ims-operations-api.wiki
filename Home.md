**IMS Operations API** 

The IMS Operations API is a service that provides REST APIs for managing the IMS resources required for IMS application deployment. The REST APIs invoke the IMS commands that are required to manage and query the IMS application resources.

You can use the IMS Operations API with the Zowe CLI Plug-in for IBM IMS. Used together, the REST APIs that are delivered with the IMS Operation API enable communication between the Zowe CLI and an IMS system and, therefore, enable you to use the Zowe CLI commands to interact with IMS resources. Alternatively, instead of using the Zowe CLI Plug-in for IMS, you can call the APIs from any REST client.

Because the REST APIs can be called from a familiar environment, the learning curve and time that’s needed for you to develop and deliver business critical applications is significantly reduced. With the IMS Operations API, an application developer no longer needs to learn how to use ISPF editors, TSO, and SPOC for deploying and provisioning IMS application resources.

Also, because you can write scripts that use the Zowe CLI commands, which, in turn, call the IMS Operations API, you can use the Zowe CLI commands and REST APIs to implement an automated CI/CD pipeline for building, delivering, and testing your IMS applications.

The IMS Operations API is a Spring Boot application which includes an embedded Tomcat server. It is packaged into a runnable jar file. Simply run it as any other generic runnable jar application. 

