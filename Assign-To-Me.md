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
    

