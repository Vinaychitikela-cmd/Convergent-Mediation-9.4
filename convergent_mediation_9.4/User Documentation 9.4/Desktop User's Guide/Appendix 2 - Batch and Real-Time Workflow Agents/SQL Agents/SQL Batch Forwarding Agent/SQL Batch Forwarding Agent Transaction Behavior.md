Emits
-----

This agent does not emit anything.

Retrieves
---------

The database transaction in the SQL forwarding agent is not consistent with the batch transaction behavior; that is, the normal batch transaction safety is not guaranteed for this agent.

If a workflow aborts, the database transaction may have been partly or completely done; however, the input file will be reprocessed and consequently can cause duplication of data if an INSERT statement is used in the forwarding agent.