**Usage**

(-memberwf | -membergrp ) \[-prereqwf ...\] \[-prereqgrp ...\] \[q\]\]\]>

This command enables you to modify the prerequisites list for an entry in a workflow group.

The workflow group name and workflow group member name are required parameters. Only one workflow group member at a time can be modified by the command. 

Options
-------

**Options**

**Description**

\[-group <group name>\]

Enter the name of the workflow group that you want to modify.

(-memberwf wf | -membergrp GRP)

Enter the name of the member that you want to modify, either a workflow or a workflow group.

\[-prereqwf wf...\]

Enter a list of workflows that the prerequisites list should include.

note

**Note!**  
Excluding this parameter sets the workflow prerequisites list of the workflow group to be empty.

**Note!**  
Excluding this parameter sets the workflow prerequisites list of the workflow group to be empty.

\[-prereqgrp grp...\]

Enter a list of workflow groups that the prerequisites list should include.

note

**Note!**  
Excluding this parameter sets the workflow-groups prerequisites list of the workflow group to be empty.

**Note!**  
Excluding this parameter sets the workflow-groups prerequisites list of the workflow group to be empty.

\[q\]

Quiet mode. Use this parameter to eliminate the display of any report during execution.

Examples
--------

**Example - Workflow Packages**

A group with workflows inside a package or several prerequisites in a package as shown respectively:

In this example:

*   The group being modified is named `GroupOfPackageWFs`, inside the folder `XE-7088`. The member workflows in this case are both called `workflow_1`, one belonging to the template `AsciiProcessingWF` and the prerequisite one belonging to the template `DiskToArchivingTemplate`, both located in the folder `XE-7088`. And both workflows are part of the package `testworkflows_1.0.`
    
*   Above example sets workflow\_2, workflow\_3 and workflow\_4. If you previously had workflow\_1 as prerequisite as in the previous example, that would be replaced. This means that any prerequisites you want to set all have to be specified in the same run.
    
*   You cannot modify a workflow group if it is part of a package and this is the reason that the `GroupOfPackageWFs` is not inside the package.
    

**Example - Execution**

In this example:

*   `AsciiWFBToRtPreprocessingGroup` is the name of the workflow group.
    
*   `TestWorkflows` is the folder where the Workflow group is present. 
    
*   You have specified that the workflow `IWFDecodeToWFBridge.workflow_1` should not start until `DiskAsciiCollToWFBridge.workflow_1` has finished running.
    

**Example - No Workflow Above**

In this example:

*   There is no member `TestWorkflows.DiskToArchivingTemplate.workflow_1` (Workflow) above `TestWorkflows.AsciiProcessingWF.workflow_1` to have as prerequisite.
    
*   Even though the command sets workflows as prerequisites of other workflows, it depends on the order specified in the workflow group editor, which you cannot change from the terminal.
    

**Example - Multiple Workflows**

You can set several workflows (or groups) to be prerequisites of one workflow, for example:

**Example - Group of Workflow Groups**

A group of workflow groups work same as group of workflows:

**Example - No Workflow Group Above**

And just like for workflows, the sequence is important:

There is no member `TestWorkflows.AsciiWFBToRtPreprocessingGroup` (workflow group) above `TestWorkflows.AsciiFromRTProcToBillingGroup` to have as prerequisite.

note

**Note!**  
All the members mentioned need to be members when the command is used. For example, if you set `workflow_4` as a prerequisite for `workflow_3`, it only works if both `workflow_4` and `workflow_3` are members of the group.

**Note!**  
All the members mentioned need to be members when the command is used. For example, if you set `workflow_4` as a prerequisite for `workflow_3`, it only works if both `workflow_4` and `workflow_3` are members of the group.

Return Codes
------------

Listed below are the different return codes for the `wfgroupmodify` command:

**Code**

**Description**

0

Will be returned if the command was successful.

1

Will be returned if the command was unsuccessful.