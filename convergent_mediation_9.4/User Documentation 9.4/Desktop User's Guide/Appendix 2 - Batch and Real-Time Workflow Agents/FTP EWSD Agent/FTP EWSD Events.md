Agent Event Messages
====================

Whenever an agent event occurs the agent generates an information message according to your configuration in the Event Notification Editor.

This section includes the event messages that can be configured for the FTP/EWSD agent.

For further information about the agent message event type, see .

*   **Ready with file:  _`filename`_**
    
    Reported along with the name of the source file that has been collected and inserted into the workflow.
    
*   **File cancelled:  _`filename`_**
    
    Reported together with the name of the current file, each time a `Cancel Batch` message is received. This assumes the workflow is _not_ aborted; please see, .
    

Debug Events
============

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see .

The agent produces the following debug events:

*   **_`Command trace`_**
    
    A printout of the control channel trace. This is only valid if **FTP command trace** in the **Advanced** tab is selected.