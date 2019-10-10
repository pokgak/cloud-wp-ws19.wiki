# API Documentation

This article documentates the Files API.

This API is designed for use in Clouddrop context. 
TODO!!!
### Services:
1. [Register](#register)
1. [Login](#login)
1. [Logout](#logout)
1. [Authenticate a token](#authenticate-a-token)
1. [Get a single user](#get-user)
1. [Update user data](#update-user)
1. [Delete a user](#delete-user)

***
# Register
## REQUEST
- **POST** `/user`
###### + HEADER
|Headername|Value|
|----------|-----|
|type      |application/xml|
###### + BODY
```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
	<name>Some Name</name>
	<email>some@address.com</email>
	<password>*******</password>
	<role>user</role>
</user>
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|204  |
###### + BODY
```xml
```
***

# Login
## REQUEST
- **GET** `/user/login`
###### + HEADER
|Headername|Value|
|----------|-----|
|Auth      |`"Basic " + encodedBase64(Email:Password)`|
###### + BODY
```xml
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|204  |
|client-token|xyz  |
###### + BODY
```xml
```
***

# Logout
## REQUEST
- **GET** `/user/logout`
###### + HEADER
|Headername|Value|
|----------|-----|
|client-token|xyz  |
###### + BODY
```xml
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|204  |
###### + BODY
```xml
```
***

# Authenticate a token
## REQUEST
- **GET** `/user/auth`
###### + HEADER
|Headername|Value|
|----------|-----|
|client-token|xyz  |
###### + BODY
```xml
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|200  |
|type      |application/xml|
###### + BODY 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<auth>
	<client-token>xyz</client-token>
	<email>some@address.com</email>
	<role>user</role>
</auth>
```
***
# Get user
## REQUEST
- **GET** `/user/{email}`
###### + HEADER
|Headername|Value|
|----------|-----|
|client-token|xyz|
###### + BODY
```xml
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|200  |
|type      |application/xml|
###### + BODY
```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
	<name>Some Name</name>
	<email>some@address.com</email>
	<password>*******</password>
	<role>user</role>
</user>
```
***

# Update user
## REQUEST
- **PUT** `/user/{email}`
###### + HEADER
|Headername|Value|
|----------|-----|
|client-token|xyz|
|type      |application/xml|
###### + BODY
```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
	<name>New Name</name>
	<email>some@address.com</email>
	<password>*******</password>
</user>
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|204|
###### + BODY
```xml
```
***

# Delete user
## REQUEST
- **DELETE** `user/{email}`
###### + HEADER
|Headername|Value|
|----------|-----|
|client-token|xyz|
###### + BODY
```xml
```
## RESPONSE
###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|204|
###### + BODY
```xml
```
***