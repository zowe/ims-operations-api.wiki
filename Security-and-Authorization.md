The IMS Operations API uses basic authentication. In order to run the API you will need to setup authentication in your application server. Doing so requires setting up a user registry and assigning users to the predefined authorization roles

The API currently defines these authorization roles:

**ims-admin**
This role allows the user access to all the APIs. 

**get-user**
This role only allows the user to run **GET** http requests.

**put-user**
This role only allows the user to run **PUT** http requests. 

**post-user**
This role only allows the user to run **POST** http requests.

**pgm-user**
This role only allows the user to run API commands pertaining to Programs.

**tran-user**
This role only allows the user to run API commands pertaining to Transactions.

**region-user**
This role only allows the user to run API commands pertaining to Regions.


The credentials are stored in the **users.xml** file in the src/main/resources folder. The user, password, and role must be specified. The password should be encrypted in Base64. 

Example:
<code>&lt;user username="admin" password="cGFzc3dvcmQ=" role="ims-admin" /&gt;</code> 





 