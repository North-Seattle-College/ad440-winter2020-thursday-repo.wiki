This wiki page describes the Key Checkout component.

The component can be found in the Components folder in KeyCheckout.js

The component does not currently require any props to work.

The component will accept optional props:

**keyId** - the database ID of the key that will be checked out. When provided this will be set to the component's state and auto-fill in the form. In current implementation user may modify in the form. Currently accepts any string. If omitted the form field will be blank and user must fill

**dueBackDate** - the default key due date to fill in the form. In current implementation user may override. Because of the form field data type, this prop must be provided as an ISO 8601 formatted date string. Generally represented as 'YYYY-MM-DD' example: '2020-02-29'. If omitted the form field will not be set and user must select a date.

Currently the form presents a submit button labeled "checkout key" and a cancel button labeled "cancel." Both of these buttons have event handlers that simply display an alert.