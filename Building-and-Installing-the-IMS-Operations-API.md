## Building and Installing the IMS Operations API

IMS Operations API uses Maven to build a deployable war file. Simply run a Maven build on the project and specify your required goals. 

## Installing the IMS Operations API

Install the IMS Operations API on a Java web application server of your choice. In this section, we provide instructions on how to install the service on either WebSphere Liberty or TomEE. 

### Installing on TomEE

•	To manually install the ims.war file on TomEE, copy the file to your TomEE **webapps** folder. Then, the .war file is automatically extracted in the same **webapps** folder.  
![tomcat webapp image](https://github.com/zowe/ims-operations-api/blob/master/wiki/tomcatwebapp.png)
 
 
•	To install the ims.war file by using Tomcat Web Application Manager, perform the following steps:

1.	Ensure TomEE is started.
2.	If you are using Tomcat Web Application Manager for the first time, define your username and password in the `$CATALINA_HOME$\conf\tomcat-users.xml` file.
3.	In a web browser, enter the following URL:  
   ```http://localhost:8080/manager```
4.	In the **Deploy** section, select the ims.war file, and then click **Deploy**. After the ims.war file is successfully deployed, the IMS Operations API is displayed in the **Applications** section of the Tomcat Web Application Manager.

### Installing on Websphere Liberty

To install the IMS Operations API on WebSphere Liberty, place the ims.war file in the **dropins** folder of your Liberty runtime. Then, when you start Liberty, the **dropins** folder is automatically scanned by Liberty, and the WAR files in the folder are automatically deployed.

### Setting up Security and Authorization

The IMS Operations API uses basic authentication, handled by the Application Server Container. The API defines a set of roles with different permissions that a user must be assigned to. For more information, consult the [Security and Authorization](https://github.com/zowe/ims-operations-api/wiki/Security-and-Authorization) page.  