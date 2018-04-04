## 1
***
### Title
Show all vehicles
### URL
http://localhost:8181/rest/vehicle/all
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"brand":[string],
"name":[string],
"type":[string],
"producedYear":[integer],
"transmission":[string],
"color":[string],
"locationID":[integer],
"available":[boolean],}
_example:_
 {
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
    }
### Success Response
**Code:** 200 OK 
**Content:**  {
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
    }
### Picture
http://prntscr.com/j0oye0
***

## 2
***
### Title
Show vehicle by ID
### URL
http://localhost:8181/rest/vehicle/get/{id}
### Method
**GET** | POST | DELETE | PUT
### URL Params
**Required:** 
id=[integer] 
example: id=2
**Optional**
### Data Params
{"id": [integer] ,
"brand":[string],
"name":[string],
"type":[string],
"producedYear":[integer],
"transmission":[string],
"color":[string],
"locationID":[integer],
"available":[boolean],}
_example:_
 {
        "id": 2,
        "brand": "Audi",
        "name": "A8",
        "type": "Limuzina",
        "producedYear": 2015,
        "transmission": "Automatic",
        "color": "White",
        "locationID": 2,
        "available": false
    }
### Success Response
**Code:** 200 OK 
**Content:** {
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
}
**Code:** 500 Internal Server Error 
**Content:** {
    "timestamp": "2018-04-04T11:00:37.969+0000",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Vehicle with given ID not found!",
    "path": "/rest/vehicle/get/1"
}
### Picture
http://prntscr.com/j0oywz ;
http://prntscr.com/j0ozhb
***

## 3
***
### Title
Insert vehicle
### URL
http://localhost:8181/rest/vehicle/insert
### Method
GET | **POST** | DELETE | PUT
### URL Params
**Required:** 
**Optional**
### Data Params
{"id": [integer] ,
"brand":[string],
"name":[string],
"type":[string],
"producedYear":[integer],
"transmission":[string],
"color":[string],
"locationID":[integer],
"available":[boolean],}
_example:_
 {
        "id": 1,
        "brand": "Renault",
        "name": "Megane",
        "type": "Limuzina",
        "producedYear": 2005,
        "transmission": "Manual",
        "color": "Black",
        "locationID": 1,
        "available": true
    }
### Success Response
**Code:** 200 OK 
**Content:** {
 {
        "id": 1,
        "brand": "Renault",
        "name": "Megane",
        "type": "Limuzina",
        "producedYear": 2005,
        "transmission": "Manual",
        "color": "Black",
        "locationID": 
              {
                 "id": 1,
                 "name": "Ilidža",
                 "address": "dfddgdsa"
              }
        "available": true
    }
} 
**Code:** 400 Bad Request 
**Content:** {
    {
    "timestamp": "2018-04-04T11:10:07.084+0000",
    "status": 400,
    "error": "Bad Request",
    "errors": [
        {
            "codes": [
                "NotNull.vehicle.locationID",
                "NotNull.locationID",
                "NotNull.com.example.vehicle.model.Location",
                "NotNull"
            ],
            "arguments": [
                {
                    "codes": [
                        "vehicle.locationID",
                        "locationID"
                    ],
                    "arguments": null,
                    "defaultMessage": "locationID",
                    "code": "locationID"
                }
            ],
            "defaultMessage": "The id must not be null!",
            "objectName": "vehicle",
            "field": "locationID",
            "rejectedValue": null,
            "bindingFailure": false,
            "code": "NotNull"
        }
    ],
    "message": "Validation failed for object='vehicle'. Error count: 1",
    "path": "/rest/vehicle/insert"
}
}
### Picture
http://prntscr.com/j0p7a0
http://prntscr.com/j0p4m5 ;
http://prntscr.com/j0p4uw
***

## 4
***
### Title
Update vehicle by ID
### URL
http://localhost:8181/rest/vehicle/update/{id}
### Method
GET | POST | DELETE | **PUT**
### URL Params
**Required:** 
id=[integer] 
example: id=1
**Optional**
### Data Params
{"id": [integer] ,
"brand":[string],
"name":[string],
"type":[string],
"producedYear":[integer],
"transmission":[string],
"color":[string],
"locationID":[integer],
"available":[boolean],}
_example:_
 {
        "id": 1,
        "brand": "Renault",
        "name": "Megane",
        "type": "Limuzina",
        "producedYear": 2005,
        "transmission": "Automatic",
        "color": "Black",
        "locationID": 1,
        "available": true
    }
### Success Response
**Code:** 200 OK 
**Content:**  {
        "id": 1,
        "brand": "Renault",
        "name": "Megane",
        "type": "Limuzina",
        "producedYear": 2005,
        "transmission": "Automatic",
        "color": "Black",
        "locationID": 1,
        "available": true
    }
**Code:** 404 Not Found
**Content:** {
     "timestamp": "2018-04-04T11:25:14.234+0000",
    "status": 404,
    "error": "Not Found",
    "message": "No message available",
    "path": "/rest/vehicle/update/1"
}
### Picture
http://prntscr.com/j0pcdt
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
