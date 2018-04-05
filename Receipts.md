**Show Receipts**
----
  Returns json data with all receipts.

* **URL**

  /receipts/all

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
        "id": 3,
        "rental": null,
        "transactionNumber": 33,
        "price": 4.44,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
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
**Show Receipt**
----
  Returns json data of Receipt with given id.

* **URL**

  /receipts/get/:id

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
        "id": 3,
        "rental": null,
        "transactionNumber": 33,
        "price": 4.44,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/get/3",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Insert Receipt**
----
  Inserts receipt with given body(json).

* **URL**

  /receipts/insert

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "rental": 2,
        "transactionNumber": 33,
        "price": 4.44,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 3,
        "rental": null,
        "transactionNumber": 33,
        "price": 4.44,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/insert",
      dataType: "json",
      type : "POST",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```


**Update Receipt**
----
  Updates receipt with given body(json).

* **URL**

  /receipts/update

* **Method:**

  `PUT`
  
*  **URL Params**

   **Required:**
 NONE

* **Data Params**

  {
        "id": 3,
        "rental": 2,
        "transactionNumber": 33,
        "price": 4.442,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 3,
        "rental": null,
        "transactionNumber": 33,
        "price": 4.442,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/insert",
      dataType: "json",
      type : "PUT",
      data: data,
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Delete Receipt**
----
  Deletes Receipt with given id.

* **URL**

  /receipts/delete/:id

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
      url: "/receipts/delete/3",
      dataType: "json",
      type : "DELETE",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Show Receipts with price less than**
----
  Returns json data of Receipts with price less than.

* **URL**

  /receipts/price/:price

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `price=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
        "id": 3,
        "rental": null,
        "transactionNumber": 33,
        "price": 4.44,
        "discount": 0,
        "dateCreated": "2018-02-24T10:10:46.000+0000"
    }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/receipts/price/100",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```