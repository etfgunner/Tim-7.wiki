# Orders microservice
Contains 3 models:
* Rentals
* Receipts
* Returns

***

Rental is main model that describes rented car. Receipt contains additional data about the car rental like transaction number, price... Returns class is used when car is returned regularly or before planned date.

Every model has implemented controllers with basic methods:
### `GET POST PUT DELETE`
***

# Rentals:
### Controllers functionalities can be accesed using the `htpp://hostname/rest/rentals`

* /all returns all rentals
* /get{id} returns rental with given id
* /update/{id} updates rental with given id and body
* /delete({id} deletes rentalwith given id
* /insert inserts new rental with given body
* /before/{date} returns all rentals rented before given date
* /after/{date} returns all rentals rented after given date
***

# Receipts:
### Controllers functionalities can be accesed using the `htpp://hostname/rest/receipts`

* /all returns all receipts
* /get{id} returns receipt with given id
* /update/{id} updates receipt with given id and body
* /delete({id} deletes receipt with given id
* /insert inserts new receipt with given body
* /price/{price} returns all receipts with price less than {price}

***

# Returns:
### Controllers functionalities can be accesed using the `htpp://hostname/rest/returns`

* /all returns all returns
* /get{id} returns return with given id
* /update/{id} updates return with given id and body
* /delete({id} deletes return with given id
* /insert inserts new return with given body
* /after/{date} returns all returns rented after given date
