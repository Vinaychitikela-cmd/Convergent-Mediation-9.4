**Usage**

This command enables you to resume the execution of a workflow, or a workflow group, that is stuck in the Hold state.

note

**Note!**  
If the workflow, or the workflow group, does not leave the Hold state after running `systemimport -holdexecution` , either due to a system crash or because you performed `Ctrl+C`, use this command to resume execution.

**Note!**  
If the workflow, or the workflow group, does not leave the Hold state after running `systemimport -holdexecution` , either due to a system crash or because you performed `Ctrl+C`, use this command to resume execution.

For further information, see mzcli - systemimport, \[ -he|-holdexecution \[ r | sr | sir | wr \] \]

For information about workflow and workflow group states, see [https://infozone.atlassian.net/wiki/x/1Lb9F](https://infozone.atlassian.net/wiki/x/1Lb9F).

Return Codes
------------

Listed below are the different return codes for the `resumeexecution` command:

**Code**

**Description**

0

Will be returned if all workflows and groups resume execution normally.

1

Will be returned if any errors occur.