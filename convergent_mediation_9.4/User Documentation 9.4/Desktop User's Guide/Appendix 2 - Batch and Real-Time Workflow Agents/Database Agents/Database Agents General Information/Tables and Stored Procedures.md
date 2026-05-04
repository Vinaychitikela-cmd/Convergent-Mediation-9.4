Working Table
=============

Following list holds information to be taken into consideration when creating the database table that a Database collection agent collects from, or a Database forwarding agent distributes to.

*   The table must have a **Transaction ID column**, dedicated to the Database agent's internal use. The column could be named arbitrary however it must be numeric with at least twelve digits. It must also not allow `NULL`.
    
*   Reading from or writing to columns defined as BLOB will have a negative impact on performance for both Database agents.
    
*   It has been proved inefficient to put an index on the **Transaction ID column**.
    
*   Entries with **Transaction ID column** set to `-1` (Mark as Collected) or `-2` (Cancel Batch) must be attended to manually at regular intervals.
    

The following example shows a working table with a **Transaction ID column** named `txn_id`.

**Example - Working table with Transaction ID column named txn\_id**

text

AfterCollectionStoredProcedureAfter Collection Stored Procedure
===============================================================

If a Database collection agent has been configured to call a stored procedure after collection, it will be called when each batch has been successfully collected and inserted into the workflow.

The procedure is expected to take one (1) parameter. The parameter must be declared as a NUMBER and the agent assigns the current Transaction ID to the parameter. The procedure must ensure that the rows with the supplied transaction ID are removed from the table, or their **Transaction ID** column is set to -1.

The following example shows such a procedure that moves the rows to another table.

**Example - After collection stored procedure**

textnote

**Note!**

It is recommended for the previously described stored procedure to use an internal cursor with several commits, not to overflow the rollback segments.

**Note!**

It is recommended for the previously described stored procedure to use an internal cursor with several commits, not to overflow the rollback segments.

Database Forwarding Target Stored Procedure
===========================================

If a Database forwarding agent has been configured to use a stored procedure as the Access Type the agent will call this procedure for each UDR that is to be distributed. The stored procedure must be defined to take the parameters needed, often including a parameter for the Transaction ID. In the dialog these parameters are assigned their values. When the procedure is called, the agent will populate each parameter with the assigned value.

The following example shows a stored procedure that selects the number of calls made by the `a_number` subscriber from another table, `calls_tab`, and uses that value to populate the target table.

**Example - Database forwarding target stored procedure**

text

Cleanup Stored Procedure
========================

If a Database forwarding agent uses a stored procedure to populate the target table, a cleanup stored procedure must be defined, that will remove all inserted entries in case of a Cancel Batch in the workflow. The procedure is expected to take one parameter. The parameter must be declared as a **NUMBER** and the agent will assign the current Transaction ID to the parameter.

The following example shows such a procedure that removes all the entries with the current Transaction ID.

**Example - Cleanup stored procedure**

text

After Forwarding Stored Procedure
=================================

The following example shows a stored procedure that marks the row as safe to read by another system.

**Example - After forwarding stored procedure**

text

The billing system must avoid reading rows that contains 'UNSAFE' in the txn\_safe\_indicator column, to ensure no data is read that could be rolled back later on.