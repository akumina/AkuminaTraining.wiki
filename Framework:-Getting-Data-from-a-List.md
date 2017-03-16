# Getting Data from a List

## Overview
When we create a Custom Widget Definition or a Customdataload callback, we can use the Akumina Framework to retrieve data from a list by passing a **request** object to the GetList method of an Akumina.Digispace.Data.SharePoint object. 

## Sample
 
The format for retrieving data is as follows. The request has the following attributes

## Request Properties

### listName
The name of the list from which we want to retrieve data. You will need to pass a string to this property

### selectFields
The columns for each item of data that we want to retrieve. You will need to pass a string containing the column names separated by columns to this property.

### isRoot
A boolean value that specifies whether or not the list is on the root site collection.

### rowLimit
The number of rows to retrieve. You will need to pass a number to this property.

### queryFilter
The CAML query expression that we are passing to the list. We will use the Akumina CAML Query Helper to construct this.

### orderBy

### isPagedResult

### PageManager

### preloadCallback