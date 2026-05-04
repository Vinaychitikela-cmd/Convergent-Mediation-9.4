Transaction Behavior
--------------------

### Emits

The agents do not emit any commands.

### Retrieves

**Setting**

**Description**

Cancel Batch

If a cancelBatch is emitted by any agent in the workflow, all data in the current transaction will be disregarded. No closing conditions will be applied.

Input/Output Data
-----------------

The agent receives UDRs of `CGAgentInUDR` type and emits UDRs of `CGAgentOutUDR`type.