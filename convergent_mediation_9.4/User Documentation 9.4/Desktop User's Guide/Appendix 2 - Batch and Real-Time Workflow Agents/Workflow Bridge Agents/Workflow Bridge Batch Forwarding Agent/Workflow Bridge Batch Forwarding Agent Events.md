Agent Message Events
--------------------

There are no agent message events for this agent.

For information about the agent message event type, see Agent Event.

Debug Events
============

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the Workflow Monitor.

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see Debug Event.

The agent produces the following debug events:

*   **Connected to local:<Forwarding agent id>.workflow\_bridge**
    
    This message is displayed when a connection has been established with a Workflow Bridge Real-time Collection agent.
    
*   **Ready with transaction <transaction number>**
    
    This message is displayed each time a transaction has been finished, that is, after endBatch.
    
*   **Disconnected**
    
    This message is displayed when a connection has been released.