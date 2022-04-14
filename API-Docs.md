# API Documentation  
  

## Description:  
This page documents the API endpoints included in this project. The contain the relative path, Method, Body, Parameters, and expected Response Bodies.

### Table of Contents

* [Accounts](#accounts)
    * [Registration](#registration)  
        * [Business Registration](#business-registration)  
        * [Admin Account Registration](#admin-registration)
        * [Employee Account Registration](#employee-registration)
    * [Session](#session)    
        * [Login](#login)  
        * [Logout](#logout)  
    * Management  
* Authentication/Authorization
* Reports

<hr>

## Accounts  
  
### Registration  
  
### Business Registration  
  
Description:  
This endpoint allows a user to create a new Business Account by providing a Business Name, and other Account Registration information such as email, password, names, and job title. The founding account will by default be an Admin Account  
  
```json
PATH:
/api/v1/accounts/register_business

METHOD: 
POST 

BODY:
{
    "token": "someToken",
    "email": "someEmail",
    "businessName": "businessName",
    "firstName": "FirstName",
    "lastName": "LastName",
    "password": "somePassword",
    "jobTitle": "Admin"
}


RESPONSE:
{
    "businessId": 100,
    "email": "someEmail",
    "password": null,
    "firstName": "FirstName",
    "lastName": "LastName",
    "timestamp": "2022-04-14T02:16:39.432+00:00",
    "jobTitle": "Admin",
    "token": "6aaaea0f137e3239508ab42173446f8e2884357440a83674e86d3c23a18105b1",
    "accountId": {
        "accountIdString": "90f0e832-fbb3-4d30-b669-9dcbd1b53672",
        "email": "someEmail",
        "businessId": 100
    },
    "accountIdString": "90f0e832-fbb3-4d30-b669-9dcbd1b53672"
}
```
### Admin Registration 
  
Description:  
New Worker accounts, can only be created by Admin Accounts of the same business. To create a new account, you will need all the new account information plus the requesting account id. 
  

```json
PATH:
/api/v1/accounts/register_admin

METHOD:
POST

BODY:
{
    "token": "a13451d11b8837f60d0ab1870084b9f5168fe21d8c17e4ae299484c60c6440a0",
    "accountId": {
        "accountIdString": "29c1563b-1d7b-4a63-bb12-5691592af0cb",
        "email": "someEmail",
        "businessId": 100
    },
    "email": "newEmail",
    "firstName": "newFirstName",
    "lastName": "newLastName",
    "password": "newsomePassword",
    "jobTitle": "newAdmin"

}


RESPONSE:
HTTPStatus: 200
```
<hr>

### Employee Registration 
  
Description:  
New Worker accounts, can only be created by Admin Accounts of the same business. To create a new account, you will need all the new account information plus the requesting account id. 
  
```json
PATH:
/api/v1/accounts/register_employee

METHOD:
POST 

BODY:
{
    "token": "a13451d11b8837f60d0ab1870084b9f5168fe21d8c17e4ae299484c60c6440a0",
    "accountId": {
        "accountIdString": "29c1563b-1d7b-4a63-bb12-5691592af0cb",
        "email": "someEmail",
        "businessId": 100
    },
    "email": "newEmailEmp",
    "firstName": "newFirstNameEmp",
    "lastName": "newLastNameEmp",
    "password": "newsomePasswordEmp",
    "jobTitle": "newAdminEmp"

}


RESPONSE:
HTTPStatus: 200
```



### Session  
  
### Login

**Description:**  
The use will log in using their email, password, and Business ID provided to them by their employer.  
  
```json  
PATH:
api/v1/account/login

METHOD:
POST

BODY:
{
    "email": "someEmail",
    "password": "somePassword",
    "businessId": 100
}

RESPONSE:
{
    "businessId": 100,
    "email": "someEmail",
    "password": null,
    "firstName": "FirstName",
    "lastName": "LastName",
    "timestamp": "2022-04-14T02:38:55.385+00:00",
    "jobTitle": "Admin",
    "token": "01090f1a5ae3b0b9e7afe3deb7f377e75c0731df120eef74a685d341d6f2df75",
    "accountId": {
        "accountIdString": "5f8d5979-718e-48c1-813c-60168cb04fc8",
        "email": "someEmail",
        "businessId": 100
    },
    "accountIdString": "5f8d5979-718e-48c1-813c-60168cb04fc8"
}
```
  
### Logout  
  
**Description:**  
The user will logout using the same authentication credentials they use for all other transactions, the Token, and accountId made of the accountIdString, email, and BusinessId. Logging out invalidates the token. Any further requests made with this token will be rejected  
  
```json  
PATH: 
api/v1/account/logout  

METHOD:
POST

BODY:
{
    "token": "01090f1a5ae3b0b9e7afe3deb7f377e75c0731df120eef74a685d341d6f2df75",
    "accountId": {
        "accountIdString": "5f8d5979-718e-48c1-813c-60168cb04fc8",
        "email": "someEmail",
        "businessId": 100
    }
}

RESPONSE:
HTTPStatus: 200
```


