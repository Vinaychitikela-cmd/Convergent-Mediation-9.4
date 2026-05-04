Agent Message Events
--------------------

Agent Event Descriptiontrue

The agent produces the following agent events:

*   **Ready with file:**  `<filename>`
    
    This event is logged for batch collection only, and is reported at the end batch, stating the name of the file currently processed.
    
*   **Ready with recovered file**
    
    Reported when a file is recovered in case of a crash.
    

Debug Events
------------

Debug Event Descriptiontrue

The agent produces the following debug events:

*   **Start collecting**
    
    This event is logged for UDR collection only and is reported when collection from the ECS starts.
    
*   **Commit started**
    
    This event is logged for UDR collection only and is reported at the end of the batch when starting to commit changes to the database.
    
*   **Commit done, consumed**  `<count>`  **UDRs**
    
    This event is logged for UDR collection only and is reported at the end of the batch upon a successful commit.