This section describes the Inter Workflow agents. The agents are used for temporary storage of stream data, merging stream data, and as gateways between real-time and batch workflows. Both agents are available in batch and real-time workflow configurations.

The Inter Workflow agents allow files to be distributed between workflows within the same system. It is especially useful when transferring data from real-time workflows to batch workflows.

The Inter Workflow agents use an Inter Workflow storage server to manage the actual data storage. The storage server can either run on an EC or the Platform. The storage server and base directory to use are configured in an Inter Workflow profile.

Several forwarding workflows may be configured to distribute batches to the same profile, however, only one collection workflow at a time can be activated to collect from it.

The Inter Workflow agents support IPv4 and IPv6 environments.

Inter Workflow-Related UDR Type
-------------------------------

You can view the default UDR type created by the Inter Workflow agent in the UDR Internal Format Browser, located in the InterWorkflow folder. To open the browser, open an APL Editor, right-click on the text pad in the editing area, and select **UDR Assistance…**.

* * *

falsetruefalsetruetruetruetruefalse

This section has the following subsections: