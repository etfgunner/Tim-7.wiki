**Show Returns**
----
  Returns json data with all returns.

* **URL**

  /returns/all

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/all",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Insert Return**
----
  Inserts return with given body(json).

* **URL****Show Return**
----
  Returns json data of Receipt with given id.

* **URL**

  /returns/get/:id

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
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/get/10",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```


  /returns/insert

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/returns/insert",
      dataType: "json",
      type : "POST",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Update Return**
----
  Updates receipt with given body(json).

* **URL**

  /returns/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test1"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test1"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/returns/insert",
      dataType: "json",
      type : "PUT",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Delete Return**
----
  Deletes Return with given id.

* **URL**

  /return/delete/:id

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
      url: "/returns/delete/10",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Show Returns after given date**
----
  Returns json data of Returns after given date.

* **URL**

  /returns/after/:date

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
        "id": 10,
        "rental": null,
        "dateReturn": "2018-04-10T22:00:00.000+0000",
        "reason": "Test"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/after/10-10-2017",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
