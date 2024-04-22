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

     3. ** Return Value**
          1. String

     4. **Usage **
          This method will receive the list of Ids and the Object Name. It will process those Ids accordingly and will update the owner in the database. 
          After processing the records, it will return the String output or the Error.

## Lightening web Component 

### Files

 1. sHL_AssignToMeComp.js
 2. sHL_AssignToMeComp.html
 3. sHL_AssignToMeComp.js-meta.xml

### Usage

This LWC Component will be used in the quick Action of any Object which will be executed headless. It is internally calling the Apex class `sHL_AssignToMeComp` and pass the Id of record to update the owner. It will receive the response from the class and inform the user in form of a toast message whether the owner is updated, or some error occurred. 

## Required Changes

* Update the test Data creation in `TestSetup `Method in `sHL_AssignToMeCompTest` test class according to your org test data creation guidelines.
* Uncomment Line 31 in `sHL_AssignToMeComp `class if you have installed `Error Logging Framework` in your org. If you want to install it, please refer https://github.com/sede-x/sf-error-log-framework


## Steps to Use the comp

**STEP 1** Install the Comp in your Org.
**STEP 2** Create a `Quick Action` on the Object for which you want to use the AssignToMe Button. Choose `Action Type` as `Lightening Web Components` and Choose `sHL_AssignToMeComp`.  
**STEP 3** Edit your Page Layout or Flexipage to include quickAction you just created.






