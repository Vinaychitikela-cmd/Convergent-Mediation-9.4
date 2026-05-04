Agent Message Events
====================

An agent message is an information message sent from the agent, stated according to the configurations made in the Event Notification Editor.

For further information about the agent message event type, see Agent Event.

  

*   **Ready with file:**  `filename`
    
    Reported, along with the name of the source file, when the file has been collected and inserted into the workflow.  
     
    
*   **File cancelled:**  `filename`
    
    Reported, along with the name of the current file, when a Cancel Batch message is received. This assumes the workflow is _not_ aborted when a Cancel Batch message is received. See FTPS Collection Agent Transaction Behavior for further information.
    

Debug Events
============

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see Debug Event.

The agent produces the following debug events:  

*   **Command trace**
    
    A printout of the control channel trace either in the Workflow Monitor or in a file.