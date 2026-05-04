In a workflow, the Categorized Grouping Agent is usually connected with one Analysis agent before and after the agent.

Analysis\_1
-----------

In the first Analysis agent a UDR of the type `CGAgentInUDR` is created and populated.

The example below shows a possible Analysis\_1 agent configuration:

**Example - Analysis\_1 agent configuration**

text

When the `CGAgentInUDR` is created, the field structure can be viewed from the  UDR Internal Format Browser. For further information, see Categorized Grouping Related UDR Types in Categorized Grouping Agent Overview.

Cat\_Group\_1
-------------

The Categorized Grouping agent is configured via the GUI, for configuration instructions see Categorized Grouping Profile.

When configured correctly incoming UDRs with different categoryIDs are collected and handled by the agent to return UDRs consisting of identical categoryID types.

The outgoing data is collected in a `CGAgentOutUDR` with the following structure.

**Example - Outgoing data collected in a CGAgentOutUDR**

text

Analysis\_2
-----------

In the Analysis\_2 agent, the CGAgentOutUDR will be processed in the way the agent is configured. In this example, one directory, one directory delimiter, and one file name are created. The CGAgentOutUDR information is thereafter put in amultiForwardingUDR and last routed to the Disk\_2 agent.

**Example - Analysis agent processing the CGAgentOutUDR**

text