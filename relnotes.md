# Release Notes for  n-odata-server
Version **0.2.0**

Generated on **2015-11-25**


## Items included in this release



**[Implement service document request](https://trello.com/c/lKUq8pE8/5-implement-service-document-request "Implement service document request")**





Implemented. When service is called via .../odata/ the service document is returned
 




**[Implement Delete requests (DELETE)](https://trello.com/c/iiNX6mWe/4-implement-delete-requests-delete "Implement Delete requests (DELETE)")**





Implemented deletion of entity by id
 




**[Implement Update request (PATCH, MERGE)](https://trello.com/c/6g9e1sUr/12-implement-update-request-patch-merge "Implement Update request (PATCH, MERGE)")**





Implemented functionality
 




**[Implement provisioning as npm package](https://trello.com/c/G2rjQ6BO/8-implement-provisioning-as-npm-package "Implement provisioning as npm package")**





Project is available now on [npmjs.org](https://www.npmjs.com/package/n-odata-server)
 




**[Implement basic Query requests (GET)](https://trello.com/c/wUUCcq1P/1-implement-basic-query-requests-get "Implement basic Query requests (GET)")**





Implementation finished
 




**[Implement $top option for GET requests](https://trello.com/c/QKfP5qWi/18-implement-top-option-for-get-requests "Implement $top option for GET requests")**





Functionality is implemented
 




**[Implement $skip option for GET requests](https://trello.com/c/BuIfw182/17-implement-skip-option-for-get-requests "Implement $skip option for GET requests")**





Functionality is implemented
 




**[Implement $count option for GET requests](https://trello.com/c/EMTlNPAG/15-implement-count-option-for-get-requests "Implement $count option for GET requests")**





functionality implemented.
If $count parameter is defined the query only returns the number of records for the defined collection / entityset
 




**[Implement server-driven paging](https://trello.com/c/8AOV46Fu/22-implement-server-driven-paging "Implement server-driven paging")**





Implemented functionality.
The config parameter can be set as option parameter in component-config.js of the server application.
E.g.
```
  &quot;n-odata-server&quot;: {
    &quot;path&quot;: &quot;/odata/*&quot;,
		&quot;maxpagesize&quot;: &quot;2&quot;
  }
````
The default value for this parameter (if not specified) is 1000.
This parameter can also be given via the URL request header
`odata.maxpagesize' so it might look like 
`Prefer odata.maxpagesize=50`
 




**[Enable customizing of odata prefix in URL](https://trello.com/c/gzhTLG9Z/23-enable-customizing-of-odata-prefix-in-url "Enable customizing of odata prefix in URL")**





Implementation finished.
The server application can define the prefix now in `server/component-config.json`.
The example above can be realized like following:
```
  &quot;n-odata-server&quot;: {
    &quot;path&quot;: &quot;/myservice/*&quot;,
		&quot;maxpagesize&quot;: &quot;200&quot;
  }
```
 




**[Return OData-Version in response header](https://trello.com/c/0oyVHflK/24-return-odata-version-in-response-header "Return OData-Version in response header")**





Function is implemented. I created a BaseRequestHandler class in which I implemented the function setODataVersion. From this base class the get-, post-, put- and delete-handler classes inherit and they call the new function when handling a request.
 




**[Implement $select option for GET requests](https://trello.com/c/0WJOQv7b/20-implement-select-option-for-get-requests "Implement $select option for GET requests")**





The parameter is evaluated when a collection or a single entity request is send by the client.
It is implemented in `odata_get.js/_applySelect`
 



