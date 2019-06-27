## Prerequisites

Before you install the IMS Operations API, ensure that the following prerequisites are met:
* [Maven](https://maven.apache.org/) is installed. Maven is used to build the IMS Operations API war file.
* IMS V14.1.0 or later is installed and running in your mainframe environment.
* The [IMS type-2 command environment](https://www.ibm.com/support/knowledgecenter/en/SSEPH2_15.1.0/com.ibm.ims15.doc.sag/system_intro/ims_typ2cmdenvion.htm) is set up.
* [IMS Connect](https://www.ibm.com/support/knowledgecenter/en/SSEPH2_15.1.0/com.ibm.ims15.doc.ccg/ims_ct_intro.htm) is configured and [IMS Connect support for IMSplex is installed](https://www.ibm.com/support/knowledgecenter/en/SSEPH2_15.1.0/com.ibm.ims15.doc.ccg/ims_ct_imsplex_install.htm)
 ** Note: The IMS Operations API requires the use of HWSCSLO1 user message exit in IMS Connect instead of HWSCSL00. 
* A Java web application server, such as [WebSphere Liberty](https://developer.ibm.com/wasdev/downloads/download-latest-stable-websphere-liberty-runtime/) or [Apache TomEE version 8.0.0-M1 or later](http://tomee.apache.org/download-ng.html), is installed.
* If you are building the application yourself, you must build with the full Oracle Java 8 SDK. Open source libraries such as OpenJDK will not work. 

## Procedure

To use the IMS Operations API to deploy IMS applications and manage application resources, perform the following high-level steps:

1. [Ensure that all prerequisites are met.](#prerequisites)
2. [Building the IMS Operations API.](https://github.com/zowe/ims-operations-api/wiki/Building-and-Installing-the-IMS-Operations-API)
3. [Install the IMS Operations API on your Java application server.](https://github.com/zowe/ims-operations-api/wiki/Building-and-Installing-the-IMS-Operations-API#installing-the-ims-operations-api)
4. [View and test the IMS Operations API in Swagger UI.](https://github.com/zowe/ims-operations-api/wiki/Viewing-and-Testing-the-IMS-Operations-API)
5. [Call the IMS Operations API.](https://github.com/zowe/ims-operations-api/wiki/Viewing-and-Testing-the-IMS-Operations-API#calling-the-ims-operations-api)