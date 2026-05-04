For information about the general transaction behavior, see the section Transactions in Workflow Monitor.

Retrieves
---------

The agent retrieves commands from other agents and, based on them, generates a state change of the file currently processed.

**Setting**

**Description**

Begin Batch

Creates and opens a target file in a temporary directory.

End Batch

Moves the file from the temporary directory to the target directory.

Cancel Batch

Deletes the current file from the temporary directory.