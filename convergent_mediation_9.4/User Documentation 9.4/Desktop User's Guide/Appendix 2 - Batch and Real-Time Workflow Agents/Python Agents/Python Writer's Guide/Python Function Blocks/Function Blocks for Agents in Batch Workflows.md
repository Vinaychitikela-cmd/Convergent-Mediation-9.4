The function blocks described in this section can only be used in Python agents in batch workflows. The available function blocks are:

*   beginBatch
    
*   drain
    
*   endBatch
    
*   endBatchHinted
    
*   cancelBatch
    
*   splittingBatch
    
*   commit
    
*   rollback
    

beginBatch
==========

note

**Note!**

This function block only applies for the Python processing agent.

**Note!**

This function block only applies for the Python processing agent.

This function block is executed at the beginning of each batch.

**Example - beginBatch function block**

drain
=====

note

**Note!**

This function block only applies for the Python processing agent.

**Note!**

This function block only applies for the Python processing agent.

This function block is called before the current batch ends. The agent must flush all internal buffers to make sure all pending data has been processed before the transaction is ended. This method is the last point in the batch processing where the agent is permitted to route data.

**Example - drain function block**

endBatch 
=========

note

**Note!**

This function block only applies for the Python processing agent.

**Note!**

This function block only applies for the Python processing agent.

This function block is executed at the end of each batch.

**Example - endBatch function block**

endBatchHinted
==============

note

**Note!**

This function block only applies for the Python collection agent.

**Note!**

This function block only applies for the Python collection agent.

This function block is called when another agent has called `hintEndBatch`. The collection agent may choose to ignore this method, that is, not to implement it if it cannot be supported.

**Example - endBatchHinted function block**

cancelBatch
===========

This function block is executed if a Cancel Batch is emitted anywhere in the workflow.

**Exampel - cancelBatch function block**

splittingBatch
==============

note

**Note!**

This function block only applies for the Python processing agent.

**Note!**

This function block only applies for the Python processing agent.

This function block is called when the collection agent has split the input batch. If the agent keeps internal buffers to be flushed differently depending on the nature of the transaction, this method serves as a hint to the `drain` call.

**Example - splittingBatch function block**

commit
======

This function block is executed for each batch when the transaction is successful. If the `commit` block fails with an exception, it will be executed again until it succeeds.

**Example - commit function block**

rollback
========

This function block is executed for a batch if it fails.

**Example - rollback function block**