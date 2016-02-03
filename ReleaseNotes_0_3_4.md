# Release Notes for  n-odata-server
Version **0.3.4**

Generated on **2016-2-3**


## Items included in this release



**[Implement Collection/$count request](https://trello.com/c/k8Q1aZED/28-implement-collection-count-request "Implement Collection/$count request")**





The request collection/$count is now supported and returns the overall number of records available in the data store.
e.g. `http://.../Customers/$count`
 




**[Implement $filter option for GET requests](https://trello.com/c/KR8K1qTB/14-implement-filter-option-for-get-requests "Implement $filter option for GET requests")**





Implemented the basic $filter options to filter collection data.
 




**[Implement Associations / Relations in metadata](https://trello.com/c/e6HDOXvh/30-implement-associations-relations-in-metadata "Implement Associations / Relations in metadata")**





Metadata now supports associations. The corresponding NavigationProperties as well as the Associations and AssociationSets are created and given out to the $metadata request
 




**[Implement return of deferred objects](https://trello.com/c/rg4USBHH/32-implement-return-of-deferred-objects "Implement return of deferred objects")**





Deferred relations are now returned by collection requests and requests to single objects
For details to deferred objects see: http://www.odata.org/documentation/odata-version-2-0/json-format/#DeferredContent
 




**[Implement Associations / Relations between EntityTypes, PART 1](https://trello.com/c/0UheWoHY/29-implement-associations-relations-between-entitytypes-part-1 "Implement Associations / Relations between EntityTypes, PART 1")**





Implemented creation and update of relations via inline updates and creates.
The following PUT request updates the Customer with id 34 and updates its contacts with ids 36 and 37. The contact with no id will be added to the contacts list  
`http://127.0.0.1:3000/odata/Customers('34')` 

```
{
    &quot;CompanyName&quot;: &quot;Alfreds Futterkiste&quot;,
    &quot;ContactName&quot;: &quot;Maria Anders&quot;,
    &quot;ContactTitle&quot;: &quot;Sales Representative&quot;,
    &quot;Address&quot;: &quot;Obere Str. 57&quot;,
    &quot;City&quot;: &quot;Hannover&quot;,
    &quot;Region&quot;: null,
    &quot;PostalCode&quot;: &quot;30159&quot;,
    &quot;Country&quot;: &quot;Germany&quot;,
    &quot;Phone&quot;: &quot;0511-0074321&quot;,
    &quot;Fax&quot;: &quot;0511-0076545&quot;,
    &quot;EMail&quot;: null,
    &quot;Rating&quot;: 4.4,
    &quot;contacts&quot;: [
      {
        &quot;firstname&quot;: &quot;Fridolin&quot;,
        &quot;lastname&quot;: &quot;Firestone&quot;,
        &quot;phone&quot;: &quot;+49 511 999999&quot;,
        &quot;mobile&quot;: &quot;+49 170 888888&quot;,
        &quot;email&quot;: &quot;f.firestoner@veryfast.com&quot;,
        &quot;address&quot;: &quot;[object Object]&quot;,
        &quot;id&quot;: 36
      },
      {
        &quot;firstname&quot;: &quot;Helmut&quot;,
        &quot;lastname&quot;: &quot;Tammen&quot;,
        &quot;phone&quot;: &quot;+49 5139 9848140&quot;,
        &quot;mobile&quot;: &quot;+49 170 8822491&quot;,
        &quot;email&quot;: &quot;h.tammen@tammen-it-solutions.de&quot;,
        &quot;address&quot;: &quot;[object Object]&quot;
      },
      {
        &quot;firstname&quot;: &quot;Alina-Kristin&quot;,
        &quot;lastname&quot;: &quot;Tammen&quot;,
        &quot;phone&quot;: &quot;+49 5139 9848140&quot;,
        &quot;mobile&quot;: &quot;+49 163 564545&quot;,
        &quot;email&quot;: &quot;alina-t@gmail.com&quot;,
        &quot;address&quot;: &quot;Magdeburg&quot;,
        &quot;id&quot;: 37
      }
    ]
    
}
``` 

When posting (POST request) this it will fail cause the id fields of the contacts have to be empty to create a new contact that is associated to a new customer
 


Implemented $links request in GET request to retrieve links to other objects. E.g.:
```
http://127.0.0.1:3000/odata/Categories(2)/$links/Products
```
This request retrieves all Products that are associated with the Category with ID = 2
 




**[Add a logging framework](https://trello.com/c/Pbvmxqwc/34-add-a-logging-framework "Add a logging framework")**





Added log4js as logging framework. This allow sophisticated logging feature similar to those of Java's log4j.
See README.md for more details.
 




**[Use more typescript typedefinitions](https://trello.com/c/cHRPJm4u/35-use-more-typescript-typedefinitions "Use more typescript typedefinitions")**





Added `typings` package to support better typescript type resolving. See [Wiki home](https://github.com/htammen/n-odata-server/wiki) for more details.
 




