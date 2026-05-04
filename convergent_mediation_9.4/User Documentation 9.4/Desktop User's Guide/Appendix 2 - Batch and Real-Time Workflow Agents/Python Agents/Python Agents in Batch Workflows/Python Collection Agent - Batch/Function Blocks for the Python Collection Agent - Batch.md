When writing code for the Python collection agent for batch, the function blocks in this section apply. For examples and further information on writing code in the Python collection agent, see Python Writer's Guide.

The following function blocks are supported by the Python collection agent:

**Function Block**

**Description**

`def initialize()`

This function block initializes resources and state.

`def execute()`

This function block is the main entry point for collection.

`def commit()`

This function block is executed for each batch when the transaction is successful.

`def rollback()`

This function block is executed for each batch when a transaction fails.

`def stop()`

This function block is called when the workflow is about to stop.

`def deinitialize()`

This function block will cleanup resources and state.

`def cancelBatch()`

This function block is executed if a Cancel Batch is emitted anywhere in the workflow.

`def endBatchHinted()`

This function block is called when another agent has called `hintEndBatch`. The collection agent may choose to ignore this method, that is, not to implement it if it cannot be supported.