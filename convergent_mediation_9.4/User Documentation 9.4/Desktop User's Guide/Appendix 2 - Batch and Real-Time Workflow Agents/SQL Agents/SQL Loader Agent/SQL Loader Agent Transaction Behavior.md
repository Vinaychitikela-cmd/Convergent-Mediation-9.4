This section includes information about the SQL Loader agent's transaction behavior. For information about general transaction behavior, see _Transactions_ in Workflow Monitor.

Emits
-----

The SQL Loader agent does not emit any commands.

Retrieves
---------

Cancel Batch. If a `cancelBatch` is emitted by any agent in the workflow, all data in the current transaction will be disregarded. No closing conditions will be applied.