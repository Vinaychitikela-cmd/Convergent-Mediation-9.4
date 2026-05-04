Agent Message Events
====================

An information message from the agent stated according to the configuration done in the Event Notification Editor.

For further information about the agent message event type, see .

  

*   **Ready with file:  _`filename`_**
    
    Reported along with the name of the source file that has been collected and inserted into the workflow.
    
*   **File cancelled:  _`filename`_**
    
    Reported along with the name of the current file, each time a cancelBatch message is received. This assumes the workflow has not been aborted. For further information, see the section, Retrieves, in .
    

Debug Events
============

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see .