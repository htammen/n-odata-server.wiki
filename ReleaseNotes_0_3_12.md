# Release Notes for  n-odata-server
Version **0.3.12**

Generated on **2016-7-8**


## Items included in this release



**[Error on get http://server:port/odata/$metadata](https://trello.com/c/f57lePwn/48-error-on-get-http-server-port-odata-metadata "Error on get http://server:port/odata/$metadata")**


  `0.3.12` 


Fixed error when requesting $metadata file reported by renanwilliam on github.
Reason: since 0.3.10 there was a circular reference between odata_commons.ts and metadata.ts
 




