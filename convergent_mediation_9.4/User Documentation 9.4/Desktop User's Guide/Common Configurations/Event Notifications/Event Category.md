An Event Category is defined in the **Event Notification** configuration. The Event Category is used to send any kind of information to a Column, as opposed to a direct mapping of a MIM resource. The Event Category name is a string which is used as an argument in the `dispatchMessage` APL function to route messages to a Column.

_The Event Category dialog, where a user-defined string is specified to be used as the Name for the Category field in an event_

When the Event Category is defined it is mapped against a Match Value in the Event setup tab. Then the defined Event Category is used as a parameter in the APL code with the `dispatchMessage` function.

###### Break