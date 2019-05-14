The IMS Operations API uses basic authentication. In order to run the API you will need to setup authentication in your application server. 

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
 