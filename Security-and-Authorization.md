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

## Tomcat Setup

Tomcat by default puts user credentials in the *tomcat-users.xml* file located in the config folder. Here, the application server admin defines users, passwords, and roles.

![tomcat user xml image](https://github.com/zowe/ims-operations-api/blob/master/wiki/tomcatusers.png)

For example:
     `<user password="password" roles="ims-admin" username="admin"/>`

Creating an entry is as easy as adding a <user> xml tag with *username*, *password*, and *roles* attributes. 

## Websphere Liberty Setup

In Liberty, a user registry must be defined in the server.xml. The example below uses a simple basic registry though other types (such as LDAP) may be used. The application xml definition must then assign users to roles in the application binding. Finally, a keystore must be defined. 

![liberty basic registry image](https://github.com/zowe/ims-operations-api/blob/master/wiki/libertyusers.png)

As seen above, Tomcat and Liberty assign roles to users differently. In Tomcat, a user is permanently assigned a role in the tomcat-users.xml file (user, password and role are all defined in the same xml tag). However, in Liberty, the basic registry only contains the username and password. The application is responsible for assigning roles to users. Thus, it's entirely possible for user1 to have different roles across different applications. 











 