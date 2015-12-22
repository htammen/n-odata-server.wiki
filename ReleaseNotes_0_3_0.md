# Release Notes for  n-odata-server
Version **0.3.0**

Generated on **2015-12-22**


## Items included in this release



**[Refactoring: change implementation language to Typescript](https://trello.com/c/5UxNZocT/26-refactoring-change-implementation-language-to-typescript "Refactoring: change implementation language to Typescript")**





- Refactoring: Changed development language to TypeScript
- Refactored all old .js files so that they are now .ts files
- Created a Gruntfile that if run automatically watches the .ts files and transpires them to .js files in the background
 


Refactored everything to Typescript so that it is compilable and running without errors.
Further adjustments are probably necessary and should be done when developing changes to existing functionality or new functions
 




**[Implement metadata request](https://trello.com/c/qOMXXBTn/6-implement-metadata-request "Implement metadata request")**





Implemented basic metadata support for OData V2. 
Basic means that the EntityTypes and corresponding EntitySets are enclosed in the metadata file.
 




**[Implement functionality for OData V2](https://trello.com/c/903NSFCC/27-implement-functionality-for-odata-v2 "Implement functionality for OData V2")**





Basic CRUD functionality realized and tested with a simple app in SAP WebIDE on HCP:smile:
 




