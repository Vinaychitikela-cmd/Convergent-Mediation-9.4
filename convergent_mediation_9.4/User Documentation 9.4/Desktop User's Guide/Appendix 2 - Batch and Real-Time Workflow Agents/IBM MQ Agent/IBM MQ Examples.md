In an IBM MQ collection agent workflow there are four different UDRs created and sent. This requires one or more agents containing APL code (Analysis or Aggregation) to be part of the workflow.

Collect and Process IBM MQ Message
----------------------------------

If "dynamic initialization" has been configured, a configRequest, including an empty MQConnectionInfo UDR, is sent to an Analysis agent at startup. The Analysis agent populates the UDR with configuration info and returns it to the IBM MQ Collection agent.

For each collected message, the IBM MQ collection agent sends an InputMessage including an MQMessage UDR to the Analysis agent. If "Auto Remove" has been configured, the message is removed from the queue and a remMessage is sent to the agent.

_Realtime workflow example - a message is collected from the IBM MQ collection agent_

### **Dynamic Initialization**

The following APL code shows you how to use dynamic initialization.

text queues = listCreate(string); listAdd(queues,"Q1.QUEUE"); listAdd(queues,"Q2.QUEUE"); info.Queues = queues; udrRoute(info); } }\]\]>

### **How to process the MQ Message**

The following APL code shows you how to process the IBM MQ message and remove it from the queue.

text

Send Messages to the IBM MQ Queue Manager
-----------------------------------------

In the following figure, the workflow forwards a message to an IBM MQ queue manager.

_Workflow example - a message is sent to a queue manager_

The following APL code shows you how to send an IBM MQ message to a queue.

text