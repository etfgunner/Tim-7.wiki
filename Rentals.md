**Show Rentals**
----
  Returns json data with all rentals.

* **URL**

  /rentals/all

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[
    {
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    },
    {
        "id": 2,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    },
    {
        "id": 11,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    },
    {
        "id": 12,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }
]`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/all",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
**Show Rental**
----
  Returns json data of Rental with given id.

* **URL**

  /rentals/get/:id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/get/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Insert Rental**
----
  Inserts rental with given body(json).

* **URL**

  /rentals/insert

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/insert",
      dataType: "json",
      type : "POST",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Update Rental**
----
  Updates rental with given body(json).

* **URL**

  /rentals/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/insert",
      dataType: "json",
      type : "PUT",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Delete Rental**
----
  Deletes Rental with given id.

* **URL**

  /rentals/delete/:id

* **Method:**

  `DELETE`
  
*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/delete/1",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Show Rentals with rental date before**
----
  Returns json data of Rentals with rental date before given.

* **URL**

  /rentals/before/:date

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `date=[date]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/before/20-10-2018",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Show Rentals with rental date after**
----
  Returns json data of Rentals with rental date after given.

* **URL**

  /rentals/after/:date

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `date=[date]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 1,
        "vehicleId": 5,
        "clientId": 33,
        "dateRented": "2018-02-24T10:10:46.000+0000",
        "dateFrom": "2018-02-24T10:10:46.000+0000",
        "dateTo": "2018-03-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/rentals/after/20-10-2013",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```