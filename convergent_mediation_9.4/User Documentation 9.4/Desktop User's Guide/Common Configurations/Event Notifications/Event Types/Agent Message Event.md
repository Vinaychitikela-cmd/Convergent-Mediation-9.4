An agent message is of informative type. An example of such message is when a database collection agent starts collecting data, or when a Disk forwarding agent is finished with a batch.

Not all agents can issue these sort of events. For further information, see the relevant agent user's guide.

The following fields are included:

*     `agentMessage` \- Message issued by the agent.
*     `agentName` \- The name of the agent.

**Fields inherited from the Base event**

The following fields are inherited from the Base event, and described in more detail in :

*   category
*   `contents` \- `Workflow: <Workflow name>, Agent: <Agent name>, Message: <message>`
*   eventName
*   origin
*   receiveTimeStamp
*   severity
*   timeStamp

**Fields inherited from the Workflow event**

The following fields are inherited from the Workflow event, and described in more detail in :

*     workflowKey
*    workflowName
*    workflowGroupName