# Introduction

`Assign to me` is a reusable comp which can be install in any org and can be used on Detail page of the objects which have owner filed to assign the record to the logged-in user. This method is extendable for list view page also to assign multiple records to the logged in user.

# Components

## Apex Class

### Class
`sHL_AssignToMeComp`

### Usage
This class will be used to assign single or multiple records to the logged-in user.

### Methods
1. `updateOwnership(recordIds, sObjName)`

     1. **Signature** 
         `public static String updateOwnership(List<Id> recordIds, String sObjName)`

     2. **Parameter**
          1. `recordIds` Type: List<Id>
          2. `sObjName` Type: String

     3.** Return Value**
          1. String

     4.**Usage **
          This method will receive the list of Ids and the Object Name. It will process those Ids accordingly and will update the owner in the database. 
          After processing the records, it will return the String output or the Error.

## Lightening web Component 

### Files

 1. sHL_AssignToMeComp.js
 2. sHL_AssignToMeComp.html
 3. sHL_AssignToMeComp.js-meta.xml





