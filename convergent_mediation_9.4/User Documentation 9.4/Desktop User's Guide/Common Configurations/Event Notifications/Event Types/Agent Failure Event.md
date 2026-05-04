An agent failure event message is not a failure literally speaking, but is reported when an agent acts upon a predefined Error Case. For instance, when duplicates are found by the Duplicate UDR Detection agent. Not all agents can issue these sort of events. For further information, see the relevant agent user's guide. The following fields are included:

*   `agentErrorMessage` \- Error message issued by the agent.
*   `agentName` \- The name of the agent.

  **Fields inherited from the Base event**

The following fields are inherited from the Base event, and described in more detail in :

*   category
*   `contents` \- `Workflow: <Workflow name>, Agent: <Agent name>, Message: <errorMsg>`
*   eventName
*   origin
*   receiveTimeStamp
*   severity
*   timeStamp

  **Fields inherited from the Workflow event**

The following fields are inherited from the Workflow event, and described in more detail in :

*   workflowKey
*   workflowName
*   workflowGroupName