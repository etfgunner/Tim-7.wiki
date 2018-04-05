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
**Show Receipts**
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