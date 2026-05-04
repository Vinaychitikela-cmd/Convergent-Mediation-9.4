Agent Message Events
====================

An information message from the agent, stated according to the configuration done in the Event Notification Editor.

For further information about the agent message event type, see .

  

*   **Ready with file:  _`filename`_**
    
    Reported along with the name of the source file that has been collected and inserted into the workflow.  
      
    
*   **File cancelled:  _`filename`_**
    
    Reported along with the name of the current file, each time a Cancel Batch message is received. This assumes the workflow is not aborted. For further information, see Retrieves in .
    

Debug Events
============

Debug messages are dispatched when debug is used. During execution, the messages are shown in the **Workflow Monitor** and can also be stated according to the configuration done in the **Event Notification Editor**.

For further information about the debug event type, see .