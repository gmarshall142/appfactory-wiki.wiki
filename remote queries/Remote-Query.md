Remote Queries consist of a adhoc query request made either from the Application Factory user interface (UI) or by 
making an HTTP request (POST) using another application or a utility such as curl or Postman.  The request is a POST 
request to the Application Factory REST API server with JSON query parameters in the request body.  Authentication 
requires a user session instance and the session cookie sent in the request header.  Query results are returned as a 
JSON result set that contains headers and result rows.  The results can be returned as HTTP results or stored on the 
application server and transferred by some other means.

## URL
Calls are made to:  
http://__*serverurl*__:__*port*__/adhoc/__*:appId*__  
https://__*serverurl*__/api/adhoc/__*:appId*__   

## JSON Request Body
The request JSON consists of an array of columns that will be returned and a 'whereClause' object that has an operator
and nested arrays of query conditions.  It is important to note that the query JSON does not have to be written by hand
as JSON but can be generated from the three Adhoc query screens (Report Builder, Ad Hoc Report, or Simple Query) The 
query JSON is used on the server to construct a SQL request on the server.

[[/images/remote query/json-request-viewer.png|Example query request JSON]]

### Columns
The columns list determines what data is returned from the query.  The columns are a simple array of column objects that
have the following properties:
* id - the appcolumns table ID
* label - the label to display 
* value - __*TBD*__
* linkColumn - how the referenced column is handled in the database; This handles the differences between column names
and JSON column names. (example of column inside a JSON column: `jsondata->>'issueid'`)
* linkColumnId - the appcolumns table ID for the referenced column [[__*TBD*__]]
### Where Clause
The where clause is an object that contains nested conditions.  The objects have the following properties:
* operator - 'any' or 'all' which translate into the query operators 'OR' and 'AND' respectively.
* conditions - the query conditions which can either have a type of 'condition' or 'group'
* type - types are:
  * 'group' - a group of nested conditions
  * 'condition' - an actual condition that is translated into SQL in the WHERE clause
* data - the condition data 
  * id - query operation (examples: "StartsWith", "Contains", "Equal", "InList", "NotStartsWith", "NotContains", 
  "NotEqual", "NotInList")
<<<<<<< HEAD
  * data - template used to create the SQL condition. (example: "|501| `[[starts with]]` {Reply}")
    * |501| - appcolumns table ID
    * `[[starts with]]` - condition operator that is replaced with the appropriate Postgres operator
=======
  * data - template used to create the SQL condition. (example: "|501| \[[starts with\]] {Reply}")
    * |501| - appcolumns table ID
    * [\[starts with\]] - condition operator that is replaced with the appropriate Postgres operator
>>>>>>> 0a1402a44e8de38fd205d05aa6c8f7b85ad93f98
    * {Reply} - the condition value
  * ref - reference appcolumns table ID: the foreign key column [[__*TBD*__]]
  * key - reference information for the apptables ID and appcolumns ID [[__*TBD*__]]

<<<<<<< HEAD
 ## Results   
The results are returned as JSON containing an array of 'headers' and an array of 'results'.
 
[[/images/remote query/json-response-viewer.png|Example query response JSON]]

### Headers
The header array consists of header objects with the following properties:
* text - the header text or label
* value - the column key that will be used in the results object
* columnname - the 'appcolumns' table ID
* displayorder - the column order in the results datatable
* datatype - the column data type (integer, string, timestampe, etc)
* tablename - the 'apptables' table ID
### Results
The results array consists of results rows with column key/value pairs.
* key - the column key which matches one of the header 'values'; examples: 'tbl_id', 'issues_issueid', 
'issuetypes_issuetypeid' 
* value - the column value for that row; examples: 928, "Test Closed", "Modification"
=======

`[[starts with]]`

    
>>>>>>> 0a1402a44e8de38fd205d05aa6c8f7b85ad93f98
