## Viewing and Testing the IMS Operations API

You can view and test in Swagger UI, which you can access in a web browser, the REST APIs that are provided in the IMS Operations API. In Swagger UI, you can also see the documentation for the APIs.

1.	Ensure that the application server that you deployed the IMS Operations API on is started.
2.	In a web browser, enter the following URL:  
   ```http://{host}:{port}/ims/apis/v1/api-docs?url=/ims/apis/v1/openapi.yaml```
3.	To test an API, expand an endpoint, click **Try it out**, and specify the API parameters. Then, click **Execute**.  


## Calling the IMS Operations API

You can use one of the following methods to call the REST APIs that are provided with the IMS Operations API to deploy IMS applications and manage application resources:

•	By using the Zowe CLI plug-in for IBM IMS. For more information on how to download, install, and use the commands that are provided in the plug-in, see [Zowe CLI plug-in for IBM IMS](https://github.com/zowe/zowe-cli-ims-plugin).

•	By using a REST client of your choice.
