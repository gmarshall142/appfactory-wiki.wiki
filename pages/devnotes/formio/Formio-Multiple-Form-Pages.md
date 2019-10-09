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
#### Displaying an Array of Data
The query returning the history records returns a query.  This repeating data is handled by using a Datagrid Component 
which is basically a content component which can be populated with other components to display data and will be repeated
for each array element set in the Datagrid's 'value' attribute.  This is set in the Data tab Calculated Value using 
javascript.  
``` javascript
value = (form.relatedData ? form.relatedData : [{}]);
```
### Rendering a History Record
[[/images/formio forms/add-edit/history-record.png|History Record]]
The data in the History records were rendered using HTML Components and the display of the data is described below.  The
array element being processed can be accessed using the __'row'__ object.
* Action - HTML Component; Display tab; Content javascript: 
``` javascript
<div class="well" style="font-weight: bold">Action:&nbsp;&nbsp;{{row.workflowactionid}}</div>
```
* History Transaction Date - HTML Component; Display tab; Content javascript: 
``` javascript
<div class="well">{{row.transactiondate}}&nbsp;</div>
```
* User Phone# - HTML Component; Display tab; Content javascript:
``` javascript
<div class="well">Phone:&nbsp;&nbsp;{{row.phone}}</div>
```
* Attachments - HTML Component that consists of a label and a <div> element where the attachment links will be created.
In the 'Custom Default Value' javascript processing is used to add a link for each element in the row.attachments (an
array).  A setTimeout is used to allow the DOM element to be rendered before attempting to append the links.    
NOTE: This was done because nesting a second Datagrid component inside of the History Datagrid component caused issues.
  * Display tab; Content javascript:
``` javascript
<div class="well">Attachments:</div>
<div id="attachments-{{row.id}}"></div> 
```  
  * Data tab; Custom Default Value javascript:
``` javascript
const div = document.getElementById(`attachments-${row.id}`);

if(div) {
  const rowId = `attachments-${row.id}`;

  setTimeout(() => {
    const divElem = document.getElementById(rowId);
	if(divElem.children.length === 0) {
      _.forEach(row.attachments, (it) => {
        const a = document.createElement("A");
		a.href = it.link;
	    a.appendChild(document.createTextNode(it.name));
        divElem.appendChild(a);
        divElem.appendChild(document.createElement("BR"));
      });
	}
  }, 200);
}
```     
* Details - HTML Component; Display tab; Content javascript:
``` javascript
<div class="well">{{row.details}}&nbsp;</div>
```
* Edit Link - HTML Component that has an onClick processing that creates an __'gotoItem'__ attribute on the 
__'historyEditBtn'__ and then clicks the button.     
NOTE: This was done because nesting a Button component inside of the History Datagrid component caused issues.
  * Display tab; Content javascript:
``` javascript
<a href="javascript:void(0)"
	id={{row.id}}
	onClick="
	var element = document.getElementById('historyEditBtn');
	element.gotoItem = {key: this.id, keyAttribute: 'relatedData.id'};
  element.click();
  "
>Edit</a>
```
  * historyEditBtn - Button Component that fires 'gotoDataItem' event when clicked
    * Display tab;
      * Action - Event
      * Button Event - gotoDataItem 
      * Hidden

### Processing gotoDataItem event
An event/action is defined for the __'gotoDataItem'__ event with a __'navigate'__ action.  Application.vue has a 
gotoDataItem function which retrieves the item where the Edit was clicked and then processes using the 
processEditAction function that saves the item to the store and then navigates to the specified page.
  
  
