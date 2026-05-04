Agent Message Events
====================

  
An information message from the agent, stated according to the configuration done in **Event Notification Editor**.

For further information about the agent message event type, see Agent Event.

*   **Ready with file**:  
    `filename`  
    Reported, along with the name of the source file, when the file is collected and inserted into the workflow.   
    

*   **File cancelled: filename**  
    Reported, along with the name of the current file, when a Cancel Batch message is received. This assumes the workflow is not aborted. For further information, refer to Netia FTP Agent Transaction Behavior.
    

Debug Events
============

Debug messages are dispatched when debug is used. During execution, the messages are shown in the **Workflow Monitor** and can also be stated according to the configuration done in the Event Notification Editor.

For further information about the agent debug event type, Debug Event.

*   **Command trace**  
    A printout of the control channel trace either in the Workflow Monitor or in a file.