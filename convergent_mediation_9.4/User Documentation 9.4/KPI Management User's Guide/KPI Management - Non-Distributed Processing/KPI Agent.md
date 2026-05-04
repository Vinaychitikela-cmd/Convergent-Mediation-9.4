The KPI agent sends incoming performance KPI calculations based on the data in the incoming `KDR` UDRs and the Service Model of the selected KPI profile. The agent routes the output to the workflow as `KPIAggregatedOutput` UDRs.

_KPI Management workflow_

Configuration
-------------

_KPI agent configuration_

**Configuration option**

**Description**

KPI Profile

Click  **Browse** to select a predefined KPI profile. The profile contains the service model configuration.

Delay

The delay setting specifies a time period that is added to the upper limit of each KPI output period. If the timestamp of a `KDR` UDR exceeds the upper limit with the added delay, it is matched with the next period and the current period is closed. For further information about periods, see KPI Management UDR Types.

Input/Output Data
-----------------

The Input/Output data is the type of data an agent expects and delivers.

The KPI Cluster In agent expects `KDR` UDRs and delivers `KPIAggregatedOutput` UDRs.

MIM
---

For information about the MIM and a list of the general MIM parameters, see Administration and Management in Legacy Desktop in the  Desktop User's Guide.

### Publishes 

**MIM Parameter**

**Description**

_Error Counter_

This MIM parameter contains the number of errors that have occurred since the workflow was started.

`Error Counter` is of the long type and is defined as a _global_ MIM context type.

_Discarded KPIs_

This MIM parameter contains the number of calculated KPIs that were discarded since they belong to a previously closed period.

`Discarded KPIs` is of the long type and is defined as a _global_ MIM context type.

_Model Config_

This MIM parameter contains the name of the KPI Profile in the agent configuration.

`Model Config` is of the string type and is defined as a _global_ MIM context type.

_Model Version_

This MIM parameter contains the version of the KPI Profile in the agent configuration.

`Model Version` is of the int type and is defined as a _global_ MIM context type.

### Accesses

This agent does not access any MIM parameters.

Agent Message Events
--------------------

There are no message events for these agents. 

Debug Events
------------

Debug messages are dispatched in debug mode. During execution, the messages are displayed in the **Workflow Monitor**.

**Example - Debug events**

Failed to match dimension:

AMERICAS, amount -> 563.75, xcountry -> Mexico)\]\]>

Failed metric calculation:

505.0)\]\]>

You can configure Event Notifications that are triggered when a debug message is dispatched. For further information about the debug event type, see  Debug Event.