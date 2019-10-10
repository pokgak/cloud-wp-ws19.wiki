# API Documentation

This article documentates the User/Auth API.

This API is designed for use in Clouddrop context. 

***
## Register

##### REQUEST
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
	<role>client</role>
</user>
```
##### RESPONSE

###### + HEADER
|Headername|Value|
|----------|-----|
|Statuscode|200  |

###### + BODY
```xml

```
***
**GET** `/user/login`

**GET** `/user/logout`

**GET** `/user/aauth`

**GET** `/user/{UUID}`

**PUT** `/user/{UUID}`

**DELETE** `user/{UUID}`