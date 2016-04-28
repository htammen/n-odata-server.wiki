# Release Notes for  n-odata-server
Version **0.3.9**

Generated on **2016-4-28**


## Items included in this release



**[Implement $orderby option for GET requests](https://trello.com/c/ILjUXIWR/16-implement-orderby-option-for-get-requests "Implement $orderby option for GET requests")**


  `0.3.9` 


Implemented basic sorting by appending $orderby to the request URL.  
Basic means that OData collections can now be sorted by a single column.  
Sorting by multiple columns or with special common expression syntax is still not supported.  

Example ascending order:

```
http://host/service.svc/Orders?$orderby=ShipCountry
```
This will sort the Orders entityset by column ShipCountry.  

Example descending order:  

```
http://host/service.svc/Orders?$orderby=ShipCountry desc
``` 
This will sort the Orders entityset by column ShipCountry in descending order.
 




**[Implement hasMany GET requests](https://trello.com/c/1LFvDjV7/43-implement-hasmany-get-requests "Implement hasMany GET requests")**


  `0.3.9` 


Implemented the GET request to retrieve all entities of a hasMany relationship.
E.g.:
A customer has many orders. The following request retrieves all orders of Customer with id 1:
hasMany: Customer(1)/orders

Thanks to [johannesrue](https://github.com/johannesrue) for implementation
 




**[Implement count for hasMany GET requests](https://trello.com/c/EzXbRF3h/44-implement-count-for-hasmany-get-requests "Implement count for hasMany GET requests")**


  `0.3.9` 


Implemented the GET request to retrieve the number of entities of a hasMany relationship.
E.g.:
A customer has many orders. The following request retrieves the number of orders of Customer with id 1:
hasMany: Customer(1)/orders/$count

Thanks to [johannesrue](https://github.com/johannesrue) for implementation
 




**[Implement belongsTo GET requests](https://trello.com/c/PUrchhdN/45-implement-belongsto-get-requests "Implement belongsTo GET requests")**


  `0.3.9` 


Implemented the GET request to retrieve the owner entity of a belongsTo relationship.
E.g.:
A order belongs to exactly one customer. The following request retrieves the Customer of an order with id 1:
belongsTo: order(1)/customer

Thanks to [johannesrue](https://github.com/johannesrue) for implementation
 




