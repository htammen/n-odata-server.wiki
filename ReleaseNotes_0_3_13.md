# Release Notes for  n-odata-server
Version **0.3.13**

Generated on **2016-7-11**


## Items included in this release



**[Problem with belongsTo relationship](https://trello.com/c/ejk7squj/49-problem-with-belongsto-relationship "Problem with belongsTo relationship")**


  `0.3.13` 


BelongsTo relationship in some cases ran into an error.
Fixed
 




**[HasOne relationship doesn't work](https://trello.com/c/QNbyGFx8/50-hasone-relationship-doesn-t-work "HasOne relationship doesn't work")**


  `0.3.13` 


Fixed. HasOne relationships leads to a timeout error when requesting data of this relationship.
Example:
Imagine a product that has exactly one productDetail object connected to it via a hasOne relationship

```
{
  &quot;name&quot;: &quot;Product&quot;,
  &quot;plural&quot;: &quot;Products&quot;,
  &quot;base&quot;: &quot;PersistedModel&quot;,
...
  &quot;relations&quot;: {
    &quot;ProductDetails&quot;: {
      &quot;type&quot;: &quot;hasOne&quot;,
      &quot;model&quot;: &quot;ProductDetail&quot;,
      &quot;foreignKey&quot;: &quot;productId&quot;
    }
  },
}
```

The following request did not work

```
http://0.0.0.0:3000/odata/Products(4)/ProductDetails
```

The problem is fixed now. Since release 0.3.10 in which some restructuring has happened this was not implemented anymore. Reimplemented it
 




**[Adjusting for Edm.Int32 key components](https://trello.com/c/jcaGOvAC/51-adjusting-for-edm-int32-key-components "Adjusting for Edm.Int32 key components")**


  `0.3.13` 


When you try to use a entity with an ID as Edm.Int32 with key, it was generating like **/EntityCollection('n')** instead **/EntityCollection(n).** 

This behavior breaks SAPUI5 command: this.getView().getElementBinding().getPath().

This fixes this situation.
 




**[Create Getting Started tutorial](https://trello.com/c/SCQOsFEy/52-create-getting-started-tutorial "Create Getting Started tutorial")**


  `0.3.13` 


Getting started [Tutorial](https://github.com/htammen/n-odata-server/wiki/tutorial_01) is available in wiki now.
 




