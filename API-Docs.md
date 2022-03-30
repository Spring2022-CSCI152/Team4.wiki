# API Documentation  
  

## Description:  
This page documents the API endpoints included in this project. The contain the relative path, Method, Body, Parameters, and expected Response Bodies.

### Table of Contents

* [Accounts](#accounts)
    * [Registration](#registration)  
        * [Business Registration](#business-registration)  
        * [Admin Account Registration](#admin-registration)
        * [Employee Account Registration](#employee-registration)
    * Session  
    * Management  
* Authentication/Authorization
* Reports

<hr>

## Accounts  
  
### Registration  
  
### Business Registration  
  
Description:  
This endpoint allows a user to create a new Business Account by providing a Business Name, and other Account Registration information such as email, password, names, and job title. The founding account will by default be an Admin Account  
  

**Path**  

```
/api/v1/accounts/register_business
```

**Method**   
```  
POST  
```  

**Body**  
```json
{
    "email": "String",
    "password": "String",
    "firstName": "String",
    "lastName": "String",
    "jobTitle": "String",
    "businessName": "String"
}
```  
  
**Response**  
```json  
{
    "businessId": "int",
    "email": "string",
    "password": null,
    "firstName": "String",
    "lastName": "String",
    "timestamp": "Date",
    "jobTitle": "String",
    "token": "String",
    "accountId": {
        "accountIdString": "String",
        "email": "String",
        "businessId": "int"
    },
    "accountIdString": "String"
}  
```
  
<hr>  

### Admin Registration 
  
Description:  
New Worker accounts, can only be created by Admin Accounts of the same business. To create a new account, you will need all the new account information plus the requesting account id. 
  

**Path**  

```
/api/v1/accounts/admin_registration
```

**Method**   
```  
POST  
```  

**Body**  
```json
{
    "token": "String",
    "requestingAccountId": "String",
    "email": "String",
    "password": "String",
    "firstName": "String",
    "lastName": "String",
    "jobTitle": "String"
}
```  
  
**Response**  
``` 
Http Status request. Will return error if invalid request, or expired token
```
<hr>

### Employee Registration 
  
Description:  
New Worker accounts, can only be created by Admin Accounts of the same business. To create a new account, you will need all the new account information plus the requesting account id. 
  

**Path**  

```
/api/v1/accounts/employee_registration
```

**Method**   
```  
POST  
```  

**Body**  
```json
{
    "token": "String",
    "requestingAccountId": "String",
    "email": "String",
    "password": "String",
    "firstName": "String",
    "lastName": "String",
    "jobTitle": "String"
}
```  
  
**Response**  
``` 
Http Status request. Will return error if invalid request, or expired token
```








