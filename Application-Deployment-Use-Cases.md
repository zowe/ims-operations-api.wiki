## Use cases and scenario

You can use the REST APIs that are provided with IMS Operations API to perform the following tasks:

* Create, define, manage, query, and delete IMS program resources for application programs.

* Create, manage, query, and delete IMS transactions and transaction resources.

* Start, stop, and display information about IMS message and application processing regions.

### Scenario: Updating an existing IMS application by using the IMS Operations API

Susan, an application developer, needs to add a new feature to an existing IMS application. To integrate and deliver the updated code for the new feature, she needs to refresh the application resources in the IMS system. 

To refresh existing IMS application resources, Susan issues the stop region API followed by the start region API:

* Stop the IMS application region
<p><t><code>PUT {host}:{port}/ims/apis/v1/{imsplex}/region/stop?jobname={jobname}</code>

* Start the IMS application region
<p><t><code>PUT {host}:{port}/ims/apis/v1/{imsplex}/region/start?jobname={jobname}</code>

* Verify the application region status
<p><t><code>GET {host}:{port}/ims/apis/v1/{imsplex}/region</code>

If the transaction or program resource does not run properly, Susan might need to restart the resource. To do this, she can invoke the following APIs to start, stop, or query the transaction or program resources:

* Query the IMS program
<p><t><code>GET {host}:{port}/ims/apis/v1/{imsplex}/pgm?name={appname}&show=STATUS</code>

* Query the IMS transaction
<p><t><code>GET {host}:{port}/ims/apis/v1/{imsplex}/tran?name={traname}&show=STATUS</code>
  
To start or stop the resources, Susan can invoke additional APIs outlined in the OpenAPI documentation. To view the Open API document for the IMS Operations API, open a web browser after you have install the IMS Operations API, and enter the URL http://{host}:{port}/ims