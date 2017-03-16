# Applies to
Digital Workplace 3.4 and above

# Overview
The CAML Query Builder is an addition to the Akumina Framework that provides an easy way of generating CAML Queries. The CAML Query Builder object only requires to inputs, an **Akumina.CamlQueryCriteria** object, which contains the properties that will be used in the query, and the **rowLimit**, which is simply the number of rows that will be returned from the list. A proper call to the CAML Query Builder will follow the format below

```javascript
var criteria = new Akumina.CamlQueryCriteria();

//assign values to criteria properties

//change the rowLimit for however many rows you want retrieved
var rowLimit = 1;

//camlQuery will be your build query
var camlQuery = Akumina.CamlQueryBuilder.Build(criteria, rowLimit);

```