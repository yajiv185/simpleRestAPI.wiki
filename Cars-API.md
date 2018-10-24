# Cars API

### Cars Insert

Method: POST/api/cars/

Send content type as text/JSON in the body of HTTP request.

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobilenos| List\<string\> | List of mobile nos.(datatype of mobile no is string) to be blocked. | Required. Length>=1 and Length<=100
reason| string | reason for blocking. | Optional. Length<=200

```json
{ 
  "mobilenos":["9879879879","9654965496"],
  "reason":"Customer Complain"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Mobile numbers successfully blocked.
400| "Message":"The request is invalid.","ModelState":{"inputs.MobileNos[x]":["mobile no is not in the correct format."],"inputs.MobileNos":["'Mobile Nos' should not be empty."],"inputs.MobileNos":["List should not contain more than 100 mobile numbers."],"Input":["Request body should not be null"]}
500| Internal Server Error


### Mobile-Number Delete

Method: DELETE/api/blockedmobiles/

Send content type as text/JSON in the body of HTTP request. In header add key="source" and value="\<to be decide by CT team\>".(length of value must be less than or equal to 30 character)

API field description:

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
mobilenos| List\<string\> | List of mobile nos.(datatype of mobile no is string) to be unblocked. | Required. Length>=1 and Length<=100
reason| string | reason for unblocking. | Optional. Length<=200

```json
{ 
  "mobilenos":["9879879879","9654965496"],
  "reason":"By mistake blocked"
}
```
## Response

ResponseCode   |   Response
----------   |   --------    
200| Mobile numbers successfully unblocked.
400| "Message":"The request is invalid.","ModelState":{"inputs.MobileNos[x]":["mobile no is not in the correct format."],"inputs.MobileNos":["'Mobile Nos' should not be empty."],"inputs.MobileNos":["List should not contain more than 100 mobile numbers."],"Input":["Request body should not be null"]}
500| Internal Server Error