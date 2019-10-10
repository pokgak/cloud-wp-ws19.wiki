# API Documentation

This article documentates the Files API.

This API is designed for use in Clouddrop context. 

### Services:
1. [Add a new File](#Add a new File)
1. [Update an existing file](#Update an existing file)
1. [Download a file](#Download a file)
1. [Delete a file](#Delete a file)
1. [List of files](#List of files)
1. [Search for a file with specific parameters](#Search for a file with specific parameters)

***
# Add a new File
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

# Update an existing file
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

# Download a file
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

# Delete a file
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
# List of files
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

# Search for a file with specific parameters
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
