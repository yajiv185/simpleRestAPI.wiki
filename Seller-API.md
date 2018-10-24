# Seller API

### Seller Get

Method: GET/api/sellers/{sellerId}/

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
sellerId | int | Id of car | Required. Must be greater than zero

## Response

ResponseCode   |   Response
----------   |   --------    
200| Ok(Json response).
400| "Input":["sellerId must be greater then 0."]
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)


### Seller Insert

Method: POST/api/sellers/

Send content type as text/JSON in the body of HTTP request.

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
cityId | int | Id of City | Required. Must be greater than zero
sellerAddress | string | Address | Required. Not empty or null
email | string | EmailId of seller | Required. valid email address
contactNumber | string | ContactNumber of seller | Required. valid contactNumber. (start with 6,7,8,9) and 10 digit 
sellerName | string | Name of seller | Required. valid name

```json
{ 
  "cityId":1,
  "sellerAddress":"12th Floor,Vishwaroop IT Park, S Pranavanandji Marg, Sector 30A, Vashi, Navi Mumbai, Maharashtra 400705",
  "email":"abc@gmail.com",
  "contactNumber":9879879879,
  "sellerName ":"ABC",
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| "Message": "Successfully inserted seller data." **SellerId**
400| "Message":"The request is invalid.","ModelState":{"inputs.cityId":["cityId must be greater than zero"],"Input":["Request body should not be null"]}
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)

### Seller Update

Method: PUT/api/sellers/{sellerId}/

**Note**:- Send only field that you want to change, remaining field will not be updated.

Send content type as text/JSON in the body of HTTP request.

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
sellerId | int | Id of car | Required. Must be greater than zero
cityId | int | Id of City | Optional. Must be greater than zero
sellerAddress | string | Address | Optional. Not empty or null
email | string | EmailId of seller | Optional. valid email address
contactNumber | string | ContactNumber of seller | Optional. valid contactNumber. (start with 6,7,8,9) and 10 digit 
sellerName | string | Name of seller | Optional. valid name

```json
{ 
  "cityId":1,
  "sellerAddress":"12th Floor,Vishwaroop IT Park, S Pranavanandji Marg, Sector 30A, Vashi, Navi Mumbai, Maharashtra 400705",
  "email":"abc@gmail.com",
  "contactNumber":9879879879,
  "sellerName ":"ABC",
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| "Message": "Successfully inserted seller data." **SellerId**
400| "Message":"The request is invalid.","ModelState":{"inputs.cityId":["cityId must be greater than zero"],"Input":["Request body should not be null"]}
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)


### Seller Delete

Method: DELETE/api/sellers/{sellerId}/

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
sellerId | int | Id of car | Required. Must be greater than zero

## Response

ResponseCode   |   Response
----------   |   --------    
200| Seller successfully deleted.
400| "Input":["carId must be greater then 0."]
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)