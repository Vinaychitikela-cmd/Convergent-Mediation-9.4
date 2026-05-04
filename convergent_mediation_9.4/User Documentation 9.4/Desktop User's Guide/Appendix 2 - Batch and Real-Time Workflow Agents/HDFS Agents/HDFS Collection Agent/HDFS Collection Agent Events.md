Agent Message Events
====================

An information message from the agent, stated according to the configuration done in the **Event Notification Editor**.

For further information about the agent message event type please refer to Agent Event.

*   **Ready with file:**  `filename`
    
    Reported along with the name of the source file that has been collected and inserted into the workflow.
    
*   **File cancelled:**  `filename`
    
    Reported along with the name of the current file, each time a Cancel Batch message is received. This assumes the workflow is not aborted; refer to HDFS Collection Agent Transaction Behavior for further information.
    

Debug Events
============

There are no debug events for this agent.