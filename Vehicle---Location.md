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
id=[integer] 
example: id=12 
**Optional**
name=[string]
_example: name=Sarajevo_
address=[string] 
_example: address=Zmaja od Bosne bb_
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