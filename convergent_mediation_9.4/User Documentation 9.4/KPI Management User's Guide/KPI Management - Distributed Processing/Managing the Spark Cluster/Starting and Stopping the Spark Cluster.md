note

**Note!**

As a prerequisite, the scripts must be prepared according toPreparing and Creating Scripts for KPI Management.

**Note!**

As a prerequisite, the scripts must be prepared according to[Preparing and Creating Scripts for KPI Management](/wiki/spaces/MD94/pages/352149045/Preparing+and+Creating+Scripts+for+KPI+Management).

Starting the Spark Cluster
--------------------------

The Spark cluster is started automatically when you start the `Spark` service. See KPI Management - External Software plus the subsections thereof for information about how to configure and start this service.

Stopping the Spark Cluster
--------------------------

note

**Note!**

The cluster stop command does not automatically trigger the output of the currently processed KPIs.To flush all data, you must start a new period for your KPIs. See KDR for more information.

Alternatively, you can manually flush all the pending KPIs to the output topic, by using the spark by using the flush scripts, which triggers an output of previously unclosed periods. Example:

`flush.sh kpiapp`

**Note!**

The cluster stop command does not automatically trigger the output of the currently processed KPIs.To flush all data, you must start a new period for your KPIs. See [KDR](/wiki/spaces/MD94/pages/352183804/KDR) for more information.

Alternatively, you can manually flush all the pending KPIs to the output topic, by using the spark by using the flush scripts, which triggers an output of previously unclosed periods. Example:

`flush.sh kpiapp`