## 1
***
### Title
Show all vehicle receipts
### URL
http://localhost:8181/rest/vehiclereceipt/all
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"vehicleID":[integer],
"costPerDay":[float],
"deposit":[float]}
_example:_
  {
        "id": 2,
        "vehicleID": 2
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Success Response
**Code:** 200 OK 
**Content:**   {
        "id": 2,
        "vehicleID": {
            "id": 2,
            "brand": "Audi",
            "name": "A8",
            "type": "Limuzina",
            "producedYear": 2015,
            "transmission": "Automatic",
            "color": "White",
            "locationID": {
                "id": 2,
                "name": "Ilidža",
                "address": "dfddgdsa"
            },
            "available": false
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Picture
http://prntscr.com/j0pjnb
***

## 2
***
### Title
Show location by ID
### URL
http://localhost:8181/rest/vehiclereceipt/get/{id}
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"vehicleID":[integer],
"costPerDay":[float],
"deposit":[float]}
_example:_
  {
        "id": 2,
        "vehicleID": 2
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Success Response
**Code:** 200 OK 
**Content:** {
    "id": 2,
    "vehicleID": {
        "id": 2,
        "brand": "Audi",
        "name": "A8",
        "type": "Limuzina",
        "producedYear": 2015,
        "transmission": "Automatic",
        "color": "White",
        "locationID": {
            "id": 2,
            "name": "Ilidža",
            "address": "dfddgdsa"
        },
        "available": false
    },
    "costPerDay": 100,
    "deposit": 10000
}
**Code:** 500 Internal Server Error 
**Content:** {
    "timestamp": "2018-04-04T11:40:37.779+0000",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Receipt with given ID not found!",
    "path": "/rest/vehiclereceipt/get/5"
}
### Picture
http://prntscr.com/j0pkvx ;
http://prntscr.com/j0pkr1
***

## 3
***
### Title
Insert vehicle receipt
### URL
http://localhost:8181/rest/vehiclereceipt/insert
### Method
GET | **POST** | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"vehicleID":[integer],
"costPerDay":[float],
"deposit":[float]}
_example:_
  {
        "id": 2,
        "vehicleID": 2
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Success Response
**Code:** 200 OK 
**Content:** {
    "id": 2,
    "vehicleID": {
        "id": 3,
        "brand": "Audi",
        "name": "A8",
        "type": "Limuzina",
        "producedYear": 2015,
        "transmission": "Automatic",
        "color": "White",
        "locationID": {
            "id": 2,
            "name": "Ilidža",
            "address": "dfddgdsa"
        },
        "available": false
    },
    "costPerDay": 100,
    "deposit": 10000
}
**Code:** 400 Bad Request 
**Content:** {
    "timestamp": "2018-04-04T10:40:29.699+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "JSON parse error: Unrecognized token 'asf': was expecting ('true', 'false' or 'null'); nested exception is com.fasterxml.jackson.core.JsonParseException: Unrecognized token 'asf': was expecting ('true', 'false' or 'null')\n at [Source: (PushbackInputStream); line: 2, column: 15]",
    "path": "/rest/location/insert"
}
***

## 4
***
### Title
Update location by ID
### URL
http://localhost:8181/rest/vehiclereceipt/update/{id}
### Method
GET | POST | DELETE | **PUT**
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"vehicleID":[integer],
"costPerDay":[float],
"deposit":[float]}
_example:_
  {
        "id": 2,
        "vehicleID": 2
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Success Response
**Code:** 200 OK 
**Content:**  {
    "id": 3,
    "vehicleID": {
        "id": 2,
        "brand": "Audi",
        "name": "A8",
        "type": "Limuzina",
        "producedYear": 2015,
        "transmission": "Automatic",
        "color": "White",
        "locationID": {
            "id": 2,
            "name": "Ilidža",
            "address": "dfddgdsa"
        },
        "available": false
    },
    "costPerDay": 100,
    "deposit": 10000
}
***

## 5
***
### Title
Delete vehicle receipt by ID
### URL
http://localhost:8181/rest/vehiclereceipt/delete/{id}
### Method
GET | POST | **DELETE **| PUT
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"vehicleID":[integer],
"costPerDay":[float],
"deposit":[float]}
_example:_
  {
        "id": 2,
        "vehicleID": 2
        },
        "costPerDay": 100,
        "deposit": 10000
    }
### Success Response
**Code:** 200 OK 
**Content:**  {
    }