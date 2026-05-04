Agent Message Event
===================

Agent Event Descriptiontrue

The agent produces the following agent message event:

*   **Ready with table/SP:**  `tablename`
    
    Reported when a stored procedure starts running, if Run SP is selected in the Database Forwarding Target tab.
    

Debug Events
============

Debug Event Descriptiontrue

The agent produces the following debug events:

*   **Rollback transaction data**
    
    Reported when the agent receives a Cancel Batch or when recovering after system abortion.
    
*   **Has deleted**  `n`  **rows in**  `tablename`
    
    Subevent to the `Rollback transaction data` event, stating the number of rows removed by each SQL `commit` command. The maximum number depends on the **Commit Window Size**.
    
*   **Try to force running Stored Procedure to Stop**
    
    Reported when stopping a workflow that has a Stored Procedure running.