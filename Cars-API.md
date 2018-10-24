# Cars API

### Cars Get

Method: GET/api/cars/{carId}/[?sendSellerInfo={value}] **parameter inside [] are optional**

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
carId | int | Id of car | Required. Must be greater than zero
value | bool | true or false(bydeafult false) | Optional

## Response

ResponseCode   |   Response
----------   |   --------    
200| Ok(Json response).
400| "Input":["carId must be greater then 0."]
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)


### Cars Insert

Method: POST/api/cars/

Send content type as text/JSON in the body of HTTP request.

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
makeId | int | MakeId of manufacturer | Required. Must be greater than zero
modelId | int | ModelId of car model | Required. Must be greater than zero
fuel | string | Fuel type like Petrol | Required. Max length 50
price | int | Price of car | Required. value>=20k & value<=1B
km | int | Km of car driven | Required. Must be less than 1M
year | int | Manufacturing year of car | Required. Must be less than or equal to today's Year and greater than 1970
sellerId | int | Owner id of car | Required. Must be greater than zero

```json
{ 
  "makeId":1,
  "modelId":1,
  "fuel":"Petrol",
  "price":100000,
  "km":15000,
  "year":2018,
  "sellerId":1,
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| "Message": "Successfully inserted car data." and **CarId**
400| "Message":"The request is invalid.","ModelState":{"inputs.makeId":["makeId must be greater than zero"],"inputs.modelId":["modelId must be greater than zero"],"Input":["Request body should not be null"]}
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)

### Cars Update

Method: PUT/api/cars/{carId}/

**Note**:- Send only field that you want to change, remaining field will not be updated.

Send content type as text/JSON in the body of HTTP request.

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
carId | int | Id of car | Required. Must be greater than zero
makeId | int | MakeId of manufacturer | Optional. Must be greater than zero
modelId | int | ModelId of car model | Optional. Must be greater than zero
fuel | string | Fuel type like Petrol | Optional. Max length 50
price | int | Price of car | Optional. value>=20k & value<=1B
km | int | Km of car driven | Optional. Must be less than 1M
year | int | Manufacturing year of car | Optional. Must be less than or equal to today's Year and greater than 1970
sellerId | int | Owner id of car | Optional. Must be greater than zero

```json
{ 
  "makeId":1,
  "modelId":1,
  "fuel":"Petrol",
  "price":100000,
  "km":15000,
  "year":2018,
  "sellerId":1,
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| "Message": "Successfully updated car data."
400| "Message":"The request is invalid.","ModelState":{"inputs.makeId":["makeId must be greater than zero"],"inputs.modelId":["modelId must be greater than zero"],"Input":["Request body should not be null"]}
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)


### Cars Delete

Method: DELETE/api/cars/{carId}/

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
carId | int | Id of car | Required. Must be greater than zero

## Response

ResponseCode   |   Response
----------   |   --------    
200| Cars successfully deleted.
400| "Input":["carId must be greater then 0."]
500| Look like something went wrong due to which we are not able to insert data, please try again and **Exception path**(in case of some Exception)