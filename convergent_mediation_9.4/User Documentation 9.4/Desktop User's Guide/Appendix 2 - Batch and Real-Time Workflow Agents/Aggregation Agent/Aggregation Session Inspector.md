The Aggregation Session Inspector enables viewing and editing of existing sessions. The data is displayed in a table where each row represents a session, with the session data ordered in columns. It is also possible to edit the contents of the sessions, that is, to change the timeout and the values of the session variables. Aggregation Session Inspector only inspects sessions stored on disk and SQL.

note649759df-e962-4f57-b36b-7660da868840

**Note!**

*   Aggregation Session Inspector is only available in the Desktop interface.
    
*   The Aggregation Session Inspector currently does not support editing or deleting for aggregation sessions stored using SQL Storages. Support for SQL storages will be planned for future releases.
    

**Note!**

*   Aggregation Session Inspector is only available in the Desktop interface.
    
*   The Aggregation Session Inspector currently does not support editing or deleting for aggregation sessions stored using SQL Storages. Support for SQL storages will be planned for future releases.
    

_The Aggregation Session Inspector_

note778f1d63-595c-4204-8f23-d4678959df5f

**Note!**  
To use the Aggregation Session Inspector, the EC specified as the **Storage Host** in the **Storage** tab of the Aggregation profile configuration must be up and running.

**Note!**  
To use the Aggregation Session Inspector, the EC specified as the **Storage Host** in the **Storage** tab of the Aggregation profile configuration must be up and running.

Searching for sessions
----------------------

searching-for-sessionsInitially, the table is empty and must be populated with data using the **Search Sessions** dialog. When you select the **Search** button, the **Search Sessions** dialog opens where you can select which group of sessions you want to view.

_Search Session dialog_

**Setting**

**Description**

Profile

Select the Aggregation profile that corresponds to the data of interest.

Timeout Period

If you select this check box you can select a timeout period from which you want to display data. You can either select the User Defined option in the **Period Type** drop-down list and then enter date and time in the **From** and **To** fields, or you can select one of the predefined time intervals in the drop-down list; **Last Hour**, **Today**, **Yesterday**, **This Week**, **Previous Week**, **Last 7 Days**, **This Month** or **Previous Month**.

UDR View

Allows a more detailed view of the UDRs in the session list. For further information about UDR Views, see the Ultra Reference Guide.

Table Toolbar
-------------

The table toolbar for the Aggregation Session Inspector presents the users with more options to manipulate the session data within the table. The following are the buttons found on the bar:

**With no sessions selected**

**Option**

**Description**

Search

Displays the Search Sessions a dialog where search criteria may be defined to identify the group of sessions to be displayed, see [https://infozone.atlassian.net/wiki/spaces/MD94/pages/352173607/Aggregation+Session+Inspector#Searching-for-sessions](https://infozone.atlassian.net/wiki/spaces/MD94/pages/352173607/Aggregation+Session+Inspector#Searching-for-sessions) for more information.

Refresh

Refreshes the table.

Validate Storage

When you select the Validate Storage button, after performing a search, all the aggregation storage session files are validated. This is done by attempting to read the session data to establish what can and cannot be read. If the storage contains references to corrupt sessions, an option to remove them is given.

Delete All

Deletes all sessions.

**With one session selected**

**Option**

**Description**

Edit Timeout

You can modify the session timeout value here. Changing the value to any time before the current time will have the session timeout during the next execution cycle on its corresponding workflow.

noteed902ddd-2dbb-4e69-bb91-d23609c6c128

**Note!**  
This field is only available when you are searching for sessions stored on disk. Sessions stored on SQL will not have this field enabled.

**Note!**  
This field is only available when you are searching for sessions stored on disk. Sessions stored on SQL will not have this field enabled.

note21a2cf9b-a983-4b41-8b06-008c04c8c512

**Note!**  
The session will acquire a lock from editing when you have opened this field to modify the timeout, preventing other users from modifying the information while you are editing it. The lock is released when you quit the dialog.

**Note!**  
The session will acquire a lock from editing when you have opened this field to modify the timeout, preventing other users from modifying the information while you are editing it. The lock is released when you quit the dialog.

_Edit timeout option_

Explore Session

Displays a new dialog where the session variables may be viewed and if Read Only was disabled in the Search Session dialog, the session variables may be edited as well.

note0fe5e1b6-bada-4d9f-adec-548ac4fe522b

**Note!**  
This field will be read-only for SQL Storage sessions. You will be able to explore the session, but you will not be able to edit it.

**Note!**  
This field will be read-only for SQL Storage sessions. You will be able to explore the session, but you will not be able to edit it.

note6d2be7d2-5666-4583-930c-aa35ca9ba9a6

**Note!**  
The session will acquire a lock from editing when you have opened this field to modify the session, preventing other users from modifying but not reading the information while you are editing it. The lock is released when you quit the dialog.

**Note!**  
The session will acquire a lock from editing when you have opened this field to modify the session, preventing other users from modifying but not reading the information while you are editing it. The lock is released when you quit the dialog.

An example of a UDR Viewer dialog:

_UDR Viewer dialog_

**With one or more sessions selected**

**Option**

**Description**

Clear Selection(s)

Unselects any highlighted sessions.

Delete

Permanently removes any selected sessions.

note16ab40f3-3193-4a16-bd9e-7df07864b0d7

**Note!**  
This field is only available when you are deleting sessions stored on disk. Sessions stored on SQL will not have this field enabled.

**Note!**  
This field is only available when you are deleting sessions stored on disk. Sessions stored on SQL will not have this field enabled.