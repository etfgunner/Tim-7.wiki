## 1
***
### Title
Show all locations
### URL
http://localhost:8181/rest/location/all
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"name":[string],
"address":[string]}
_example:_
{"id":1,
"name":"Ilidža",
"address":"dfddgdsa"}
### Success Response
**Code:** 200 OK 
**Content:**  {
        "id": 1,
        "name": "Ilidža",
        "address": "dfddgdsa"
    },
    {
        "id": 2,
        "name": "Ilidža",
        "address": "dfddgdsa"
    },
    {
        "id": 3,
        "name": "Tarčin",
        "address": "fasfdsafdsa"
    },
    {
        "id": 4,
        "name": "Ilidža",
        "address": "Neka adresa"
    }
### Picture
http://prntscr.com/j0npkm
***

## 2
***
### Title
Show location by ID
### URL
http://localhost:8181/rest/location/get/{id}
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"name":[string],
"address":[string]}
_example:_
{"id":1,
"name":"Ilidža",
"address":"dfddgdsa"}
### Success Response
**Code:** 200 OK 
**Content:**  {
        "id": 1,
        "name": "Ilidža",
        "address": "dfddgdsa"
    }
**Code:** 500 Internal Server Error 
**Content:** {
    "timestamp": "2018-04-04T09:33:13.595+0000",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Location with given ID not found!",
    "path": "/rest/location/get/7"
}
### Picture
http://prntscr.com/j0nr19 ;
http://prntscr.com/j0oo51
***

## 3
***
### Title
Insert location
### URL
http://localhost:8181/rest/location/insert
### Method
GET | **POST** | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"name":[string],
"address":[string]}
_example:_
{"id":1,
"name":"Ilidža",
"address":"dfddgdsa"}
### Success Response
**Code:** 200 OK 
**Content:**  {
        "id": 1,
        "name": "Ilidža",
        "address": "dfddgdsa"
    }
**Code:** 400 Bad Request 
**Content:** {
    "timestamp": "2018-04-04T10:40:29.699+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "JSON parse error: Unrecognized token 'asf': was expecting ('true', 'false' or 'null'); nested exception is com.fasterxml.jackson.core.JsonParseException: Unrecognized token 'asf': was expecting ('true', 'false' or 'null')\n at [Source: (PushbackInputStream); line: 2, column: 15]",
    "path": "/rest/location/insert"
}
### Picture
http://prntscr.com/j0oqn9 ;
http://prntscr.com/j0oqs0 ;
http://prntscr.com/j0oqac ;
http://prntscr.com/j0oqe9
***

## 4
***
### Title
Update location by ID
### URL
http://localhost:8181/rest/location/update/{id}
### Method
GET | POST | DELETE | **PUT**
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"name":[string],
"address":[string]}
_example:_
{"id":1,
"name":"Ilidža",
"address":"dfddgdsa"}
### Success Response
**Code:** 200 OK 
**Content:**  {
        "id": 1,
        "name": "Ilidža",
        "address": "dfddgdsa"
    }
**Code:** 400 Bad Request 
**Content:** {
    "timestamp": "2018-04-04T10:45:56.674+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "JSON parse error: Unrecognized token 'ajla': was expecting ('true', 'false' or 'null'); nested exception is com.fasterxml.jackson.core.JsonParseException: Unrecognized token 'ajla': was expecting ('true', 'false' or 'null')\n at [Source: (PushbackInputStream); line: 2, column: 16]",
    "path": "/rest/location/update/1"
}
### Picture
http://prntscr.com/j0oro2 ;
http://prntscr.com/j0orsd ;
http://prntscr.com/j0orz8 ;
http://prntscr.com/j0os3e
***

## 5
***
### Title
Delete location by ID
### URL
http://localhost:8181/rest/location/delete/{id}
### Method
GET | POST | **DELETE **| PUT
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"name":[string],
"address":[string]}
_example:_
{"id":1,
"name":"Ilidža",
"address":"dfddgdsa"}
### Success Response
**Code:** 200 OK 
**Content:**  {
    }
**Code:** 500 Internal Server Error 
**Content:**  {
    "timestamp": "2018-04-04T10:52:13.333+0000",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Location with given ID not found!",
    "path": "/rest/location/delete/5"
    }
### Picture
https://prnt.sc/j0ovwr
http://prntscr.com/j0ov78
***
