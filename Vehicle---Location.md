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
http://prntscr.com/j0nr19
http://prntscr.com/j0oo51
***