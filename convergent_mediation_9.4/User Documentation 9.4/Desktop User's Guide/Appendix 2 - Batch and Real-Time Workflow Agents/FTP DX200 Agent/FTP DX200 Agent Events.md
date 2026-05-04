Agent Message Events
====================

An information message from the agent, stated according to the configuration done in the Event Notification Editor.

For further information about the agent message event type, see .

*   **Ready with file:  _`name`_**
    
    Reported together with the name of the control (TTTCOFxx.IMG) and data file that have been collected and inserted into the workflow.
    
*   **File cancelled:  _`name`_**
    
    Reported together with the name of the current file, each time a Cancel Batch message is received. This assumes the workflow is  _not_  aborted; please see, Transaction behavior, Cancel Batch.
    

Debug Events
============

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see .

The agent produces the following debug events:

  

*   **Command trace**
    
    A printout of the control channel trace. This is only valid if **FTP command trace** in the **Advanced** tab is selected.