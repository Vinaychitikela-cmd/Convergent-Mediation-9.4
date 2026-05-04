To open the SQL Forwarding agent configuration dialog from a workflow configuration, do one of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

The **Agent Configuration** contains configuration data that is related to the target database and the UDR Type.

_SQL Batch Forwarding Agent Configuration dialog_

**Setting**

**Description**

Database

Profile defining the database that the agent is supposed to connect to and forward data to.

When selecting the **Browse** button next to the field, it will open a browser where one and only one database profile can be selected. For further information about database profile setup, see Database Profile.

UDR Type

The UDR type that the agent accesses as input type.

When selecting the **Browse** button next to the field, it opens the **UDR Internal Format Browser,** and only one UDR type can be selected.

SQL Statement

The user enters an SQL statement that the system should send to the database.

By right-clicking in the pane, selecting **MIM Assistance...**, the **MIM Browser** appears.

The user can select a MIM value to be used in the SQL query. The _value_ of the MIM will be used in the SQL query during execution. The name of the MIM Value, for example "Workflow. Batch Count," will be displayed in blue color as "$(Workflow.Batch Count)" in the text field.

By right-clicking in the pane, selecting **UDR Assistance...**, the **UDR Internal Format Browser** appears.

The user can select a field from the UDR specified in the UDR Type selector. The name of the UDR field name for example "UDR.Fieldname," will be displayed in green color as "$(UDR.Fieldname)" in the text field. If the input type UDR is changed after writing the SQL syntax, the GUI validation will fail (unless the different UDRs have identical field names). The field value will be used as an input variable in the SQL Statement in the same way as MIM values do.

There is support for Stored Procedures. When using the forward agent, use JDBC to call a stored procedure in the same way as a normal call.

The exact supported syntax for stored procedures varies between databases. An example of a procedure with two input arguments could have a SQL statement looking like this:

**Example - Calling a Stored Procedure with UDR Fields**

CALL test\_proc($(UDR.field1), $(UDR.field2))

note

**Note!**  
The statement syntax of the statement will not be validated in the GUI, but references to MIM values are validated. If an incorrect SQL statement is entered, this will generate an exception during runtime.

**Note!**  
The statement syntax of the statement will not be validated in the GUI, but references to MIM values are validated. If an incorrect SQL statement is entered, this will generate an exception during runtime.

**Commit Criteria**

Use Prepare Call

Enable this checkbox to allow the SQL Forwarding agent to use prepareCall when using the agent to conduct the SQL operations. When left unchecked, the SQL Forwarding agent will use preparedStatement for all its SQL operations.

Commit Window Size

The number of UDRs to be processed between each database `commit` command. This value may be used to tune the performance. If tables are small and contain no Binary Objects, the value may be set to a higher value than the default. The default is 1000.

A number field where it is possible to enter an integer number. If the check box is enabled the agent will call commit on the database after reaching the specified number of successful executions. It will also call commit when receiving endBatch. If the check box is disabled, the agent inserts every 500 UDRs and only does a commit when receiving endBatch.

note

**Note!**  
When you set the commit window size value to 0, it will disable the check box. This change will be reflected when you re-open the configuration window.

**Note!**  
When you set the commit window size value to 0, it will disable the check box. This change will be reflected when you re-open the configuration window.

**Exception Handling**

Route on SQL Exception

Check to prevent the workflow from aborting when selected exceptions occur. Such exceptions are filtered by the rule that you specify in the  **Regular Expression Criteria** editing pane. Instead of aborting the workflow due to these exceptions, the workflow proceeds to the agent to which you can now route the selected exceptions.

note

**Note!**  
Since the error message contains a line feed, the regular expression has to be adjusted according to this.

Start the regular expression with "(?s)" to ignore linefeed, for example:

(?s).\*ORA-001.\*

**Note!**  
Since the error message contains a line feed, the regular expression has to be adjusted according to this.

Start the regular expression with "(?s)" to ignore linefeed, for example:

(?s).\*ORA-001.\*

Clear to abort the workflow on the occurrence of any exception.

Upon Exception, route the entire executed batch instead of single UDR

Select this check box to prevent the workflow from retrying each UDR if prepareStatement.execute fails, causing an Exception. If you select this check box, an errorUDRList is routed instead of an errorUDR.

Regular Expression Criteria

Use the Java Regular Expression syntax convention when you enter the expression that selects the SQL error messages. The SQL errors that match these criteria enable the agent to identify the data that should be routed further along the workflow.

When the agent identifies erroneous data, it generates an Agent Message Event. For further information, see Agent Event.

**Warning!**  
Never use MediationZone platform database tables as output targets. Doing so can cause serious data corruption and may render the system unusable.