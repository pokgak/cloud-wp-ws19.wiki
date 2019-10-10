
# API Documentation

This article documentates the User/Auth API.

This API is designed for use in Clouddrop context. 

### Services:
1. [Register](#register)
1. [Login](#login)
1. [Logout](#logout)
1. [Authenticate a token](#authenticate-a-token)
1. [Get a single user](#get-user)
1. [Update user data](#update-user)
1. [Delete a user](#delete-user)

## Register
### REQUEST
>**POST** `/user`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Content-Type|application/json|
>###### BODY
>```json
>{
>  "name": "Some Name",
>  "email": "some@mail.com",
>  "password": "********"
>}
>```
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|204  |
***

## Login
### REQUEST
>**GET** `/user/login`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization      |`Basic <encodedBase64(Email:Password)>`|
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|204  |
>|Authorization|`Bearer <JSON Web Token>`|
***
## Logout
### REQUEST
>**GET** `/user/logout`
>######  HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization|`Bearer <JSON Web Token>`|
### RESPONSE
>######  HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|204  |
***

## Authenticate a token
### REQUEST
>**GET** `/user/auth`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization|`Bearer <JSON Web Token>`|
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|200  |
>|Content-Type|application/json|
>###### BODY 
>```json
>{
>  "jws": "<JSON Web Token>",
>  "email": "some@email.com",
>  "role": "user"
>}
>```
***
## Get user
### REQUEST
>**GET** `/user/{email}`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization|`Bearer <JSON Web Token>`|
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|200  |
>|Content-Type|application/json|
>###### BODY
>```json
>{
>  "name": "Some Name",
>  "email": "some@mail.com",
>  "password": "********",
>  "role": "user"
>}
>```
***

## Update user
### REQUEST
>**PUT** `/user/{email}`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization|`Bearer <JSON Web Token>`|
>|Content-Type|application/json|
>###### BODY
>```json
>{
>  "name": "New Name",
>}
>```
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|204|
***

## Delete user
### REQUEST
>**DELETE** `user/{email}`
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Authorization|`Bearer <JSON Web Token>`|
### RESPONSE
>###### HEADER
>|Headername|Value|
>|----------|-----|
>|Statuscode|204|
***