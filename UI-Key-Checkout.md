This wiki page describes the Key Checkout component.

The component can be found in the Components folder in KeyCheckout.js

The component does not currently require any props to work, but under normal operations it will have limited function if it does not at least receive allKeys.

The component renders a relatively simple form that, on submit, sends an API PUT call. As of writing the the PUT call reports success but does not actually update the database.

The component will accept optional props:
**allKeys** - An array containing all the keys, used for the modal selector.

**allKeyholders** - An array containing all the keyholders, used to auto-fill when routed here from a card.

**propKeybundleId** - the database ID of the key that will be checked out. When provided this will be set to the component's state and auto-fill in the form. In current implementation user may modify in the form. Currently accepts any string. If omitted the form field will be blank and user must fill

**propKeybundleStatusId** - The status ID, will pre-fill the form if provided.

**propKeyholderId** - The ID of the keyholder, will pre-fill the form if provided. Usually gets filled from modal though.

**propDueBackDate** - The date the key is expected returned, will pre-fill the form if provided.

Currently the form presents a submit button labeled "checkout key" and a cancel button labeled "cancel." Both of these buttons have event handlers that simply display an alert.