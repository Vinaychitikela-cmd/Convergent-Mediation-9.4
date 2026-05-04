Input/Output Data
-----------------

This section includes information about the data type that the agent expects and delivers.

The agent receives and produces the UDR type `KafkaRecords`. 

Meta Information Model (MIM)
----------------------------

MIMtrue

### Published MIMs

**MIM Parameter**

**Description**

`<Route> Queue Full Count`

This MIM parameter contains the number of `KafkaRecords` UDRs left in the queue in the route out of the agent.

`<Route> Queue Full Count` is of the `long` type and is defined as a _global_ MIM context type.

`<Route> Queue Full Size`

This MIM parameter contains the queue size of the `KafkaRecords` UDRs in the route out of the agent.

`<Route> Queue Size` is of the `long` type and is defined as a _global_ MIM context type.