Input/Output Data
-----------------

The Amazon Collection Agent retrieves messages from Amazon SQS and converts them to UDRs of type `SqsCollectorCygleUDR.`

MIM
---

MIMtrue

### Publishes

The Amazon Collection Agent publishes the following MIMs:

**MIM Parameter**

**Description**

_<Route> Queue Full Count_

This MIM parameter contains the amount of Cycle UDRs left in the queue in the route out of the agent.

`<Route> Queue Full Count` is of the `long` type and is defined as a _global_ MIM context type.

_<Route> Queue Size_

This MIM parameter contains the queue size of the Cycle UDRs in the route out of the agent.

`<Route> Queue Size` is of the `long` type and is defined as a _global_ MIM context type.

_<Route> UDRs_

This MIM parameter contains the amount of Cycle UDRs that were routed out of the agent.

`<Route> UDRs` is of the `long` type and is defined as a _global_ MIM context type.

### Accesses

The Amazon Collection Agent does not access any MIM parameters.