**Usage**

<'Workflow' | workflow service | agent> ...\]\]>

Debug
-----

The command accepts wild cards, such as '\*' and '?'. For further information see mzsh Textual Pattern Matches.

To turn the debug on for a workflow:

/ wfcommand Workflow debug on\]\]>

To turn the debug for a workflow off:

/ wfcommand Workflow debug off\]\]>

Supervision
-----------

By stating the Supervision service you can select to trigger and clear supervision actions with the `wfcommand` command.  
If you want to use the wfcommand to trigger the Supervision service, you can append the following instructions:

### manual

`manual` has the following syntax: `manual [-action actionName actionParameters]`

Simply entering manual will deactivate the Supervision Service configurations and switch to manual mode, which means that no conditions will be evaluated and no actions will be executed.

When using the `-action` option, the syntax will be as follows:

Usage: `manual -action overload ( <ratio> | -trigger | -clear ) [strategy]`

**Option**

**Description**

ratio

If you want to trigger overload and reject a specific ratio of incoming requests, e g reject every fifth request, you can enter the ratio number here. 2 equals every second request, 5 equals every fifth request, etc.

\-trigger

Use this option if you want to trigger overload for everything. An event will then be sent out for monitoring purposes. This will disable the automatic Supervision configuration.

\-clear

Use this option if you want to clear overload for everything. Any Diameter/Radius overload protection strategies will be cleared and no requests will be rejected. The automatic Supervision configuration will then be disabled.

note**Note!**  
Using this option will not enable the automatic Supervision configuration. **Note!**  
Using this option will not enable the automatic Supervision configuration. 

\[strategy\]

Use this option to state a specific Diameter/Radius strategy, e g Diameter\_AbortSessionRequest, Diameter\_CCEventRequest, etc. See the [https://infozone.atlassian.net/wiki/x/zjL8F](https://infozone.atlassian.net/wiki/x/zjL8F) for further information about these strategies.

### automatic

`automatic` is used to revert to automatic Supervision configuration.

When switching from automatic to manual mode, all active overload protection will remain active. However, in the opposite direction, when switching from manual to automatic mode, all active overload protection will be reset and the appropriate overload protection will be set by the automatic rules.

Each time you switch between manual an automatic mode, an entry will be logged in the System Log for monitoring purposes.

**Example -Switching from manual to automatic supervision configuration**

To trigger overload protection for a workflow:

/ wfcommand "Supervision" manual -action overload -trigger\]\]>

An event will then be sent out for monitoring purposes.

To clear overload protection for a workflow:

/ wfcommand "Supervision" manual -action overload -clear\]\]>

To reject every fifth Diameter AbortSessionRequest in a workflow:

/ wfcommand "Supervision" manual -action overload 5 Diameter\_AbortSessionRequest\]\]>

To switch back to automatic mode:

/ wfcommand "Supervision" automatic\]\]>

See the [https://infozone.atlassian.net/wiki/x/zjL8F](https://infozone.atlassian.net/wiki/x/zjL8F)  for further information about Supervision Service, Diameter, Radius, and overload.

Aggregation and Diameter agents
-------------------------------

The Aggregation and Diameter agents allows the user to interact with the flow of data via the wfcommand. See [https://infozone.atlassian.net/wiki/x/3r78F](https://infozone.atlassian.net/wiki/x/3r78F) and [https://infozone.atlassian.net/wiki/x/ZsP9F](https://infozone.atlassian.net/wiki/x/ZsP9F) for more information on these agents.

GTP agent
---------

The GTP agent allows the user to view the MIM counters via the wfcommand. For further information, see [https://infozone.atlassian.net/wiki/x/jkb9F](https://infozone.atlassian.net/wiki/x/jkb9F) in the Desktop user's guide. 

The request counters and the timestamp, which are published as MIM values are also possible to view from the commandline tool.

Syntax to run the wfcommand function in mzsh:  
`mzsh wfcommand <Workflow Name> <Agent Name> printcounters`

**Parameters**

**Description**

`Workflow Name`

Name of the workflow which contains the GTP agent.

`Agent Name`

Name of the GTP agent in the workflow.

**Example - Executing the wfcommand**

Return Codes
------------

Listed below are the different return codes for the wfcommand command:

**Code**

**Description**

1

Will be returned if command line arguments are missing.

2

Will be returned if no matching workflows can be found, or if the workflow is not running.

3

Will be returned if the target agent cannot be found, or if the agent is not accepting/supporting the command.