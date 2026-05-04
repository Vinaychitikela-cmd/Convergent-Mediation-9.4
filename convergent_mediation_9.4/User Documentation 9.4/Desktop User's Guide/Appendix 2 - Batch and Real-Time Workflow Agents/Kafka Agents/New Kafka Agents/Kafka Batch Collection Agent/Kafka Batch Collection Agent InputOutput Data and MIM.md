Input/Output Data    
---------------------

This section describes the data type that the agent expects and delivers.

The agent retrieves messages from Kafka and creates one `KafkaRecord` UDR per message.

true

Meta Information Model (MIM)
----------------------------

MIMtrue

### Published MIMs

**MIM Parameter**

**Description**

Estimated Lag

Estimated lag is the sum of the currently outstanding messages for the assigned topic/partitions for this agent.

Estimated Lag is of type long and is defined as a _header_ MIM context type.