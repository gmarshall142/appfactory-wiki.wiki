# Formio Multiple Form Pages

Displaying pages that provide the ability to update multiple tables present a problem since the Applications.vue loads
a record from a single table.  An example of this would be the Test application workflow request maintenance page.

[[/images/formio forms/add-edit/vtamp-update-page.png|VTAMP Update Page with History List]]

### Querying the Second Table Data
When loading the Application.vue Vue page the form data is loaded by defining an event/action for the event _'load'_ 
performing the action _'loadedit'_ or _'loaddetail'_.  Both actions load the form.  
* Loadedit is used when navigating from a page containing a Datatable after the user selects to edit one of the lines 
in the datatable.  Prior to navigating to the maintenance page the selected row is stored in the store and when the 
loadedit action is processed the data is retrieved from the store and loaded into the form.
* Loaddetail is used in a similar way retrieveing the selected row, but then calling server using a 'url' parameter 
which calls the REST API (currently '/appform/record/:formid/:recordid' where the parameters are the form ID and the 
record ID to load).  This allows the page to customize the data that will be used retrieving related field values as 
well as the row data.    

In order to retrieve customized data for a second set of data (i.e., History records) an new action was added called 
__'relatedrecord'__ which allows the definition of a specific URL and parameters that will be sent with the request in a 
POST request.
``` javascript
{"url":"/appquery/1","params":{"recordid":":id","appcolumnid":485}}
```
The JSON is used in the following way:
* url - the query to call, in this case the REST API for application queries running query whose ID is 1.
* params - page data that is sent in a POST request as the body.  This data is retrieved from the store similar to 
'loadedit'.   
    * recordid - the record ID for the record being edited
    * appcolumnid - hard coded appcolumnid for the column that provided the foreign key relation to the record being
    edited.

The __relatedrecord__ query results are then loaded into the forms _'relatedData'_ attribute where they can be accessed
by the Formio components.

In the Work Request Maintenance screen example the secondary data is the History records for the work request.  Each
time the work request is edited a history record is created.  The history records are listed at the bottom of the page.  
[[/images/formio forms/add-edit/work-request-maintenance-with-history.png|Work Request Maintenance Page with History List]]  

### Formio Display of the Second Table Data


