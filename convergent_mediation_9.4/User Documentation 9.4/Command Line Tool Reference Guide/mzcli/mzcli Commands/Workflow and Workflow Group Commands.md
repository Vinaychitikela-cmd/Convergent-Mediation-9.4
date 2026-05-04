Apart from general `mzcli` commands, there are specific `mzcli` commands for Workflows and Workflow Groups.

*   If a command starts with `wf` it relates to Workflows
    
*   If a command starts with `wfgroup` it relates to Workflow Groups
    

Workflow and Workflow Group commands accept wild cards, such as '\*' and '?'. For further information about pattern match expressions see Textual Pattern Matches(4.3).

Workflow Commands
-----------------

wf

With Workflow commands you compare a single pattern match expression, or several, with the full workflow name, `<folder name>.<workflow configuration name>.<workflow name>`, of all the workflows.

Workflow Group Commands
-----------------------

wfg

With Workflow Group commands, you compare a single pattern match expression, or several, with the workflow group name, `<folder name>.<workflow group name>`, of all the workflows.

The following Workflow and Workflow Group commands are suppored: