Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The UI Builder agent receives and produces `UICycle` (UIBuilder) types.

MIM
===

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop.

Publishes
---------

MIM Value

**Description**

_Discarded UI Builder UDRs_

This MIM parameter contains the number of discarded Cycle UDRs due to errors.

`Discarded UI Builder UDRs` is of the `long` type and is defined as a _global_ MIM context type.

_Error Response Sent_

This MIM parameter contains the error number sent back to the REST client.

`Error Response Sent` is of the `long` type and is defined as a _global_ MIM context type.

_HTTP Method Requests Received_

This MIM parameter contains a map of the HTTP methods that were received from the REST client request.

`HTTP Method Requests Received` is of the `map<string,long>` type and is defined as a _global_ MIM context type.

_Outstanding Requests_

This MIM parameter contains the number of outstanding requests that the agent is handling. The value of this MIM parameter is reset when the workflow is started.

`Outstanding Requests` is of the `long` type and is defined as a _global_ MIM context type.

_<Route> Queue Full Count_

This MIM parameter contains the amount of Cycle UDRs left in the queue in the route out of the UI Builder agent.

`<Route> Queue Full Count` is of the `long` type and is defined as a _global_ MIM context type

_<Route> Queue Size_

This MIM parameter contains the queue size of the Cycle UDRs in the route out of the UI Builder agent.

`<Route> Queue Size` is of the `long` type and is defined as a _global_ MIM context type

_<Route> UDRs_

This MIM parameter contains the amount of Cycle UDRs that were routed out of the UI Builder agent.

`<Route> UDRs` is of the `long` type and is defined as a _global_ MIM context type

_Requests Received_

This MIM parameter contains the amount of requests the UI Builder agent has received throughout its execution.

`Requests Received` is of the `long` type and is defined as a _global_ MIM context type

_Response Sent_

This MIM parameter contains the amount of responses the UI Builder agent has sent back to clients throughout its execution.

`Response Sent` is of the `long` type and is defined as a _global_ MIM context type

_Timeout Requests_  

This MIM parameter contains the number of timeout errors that have occurred.

`Timeout Requests` is of the `long` type and is defined as a _global_ MIM context type.

Accesses
--------

The agent does not access any MIM parameters.