Agent Message Events
--------------------

An information message from the agent, stated according to the configuration done in the Event Notification Editor.

*   **Ready with file:** `filename`
    
    Reported along with the name of the source file that has been collected and inserted into the workflow.
    
*   **File canceled:** `filename`
    
    Reported along with the name of the current file, each time a Cancel Batch message is received. This assumes the workflow is not aborted; refer to GCP Storage Collection Agent Input/Output Data and MIM.
    

Debug Events
------------

There are no debug events for this agent