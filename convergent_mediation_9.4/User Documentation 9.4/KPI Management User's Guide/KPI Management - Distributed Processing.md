The following scheme demonstrates a KPI Management provisioning and processing scenario.

_Provisioning and processing_

The steps used (the subsequent pages will describe this in more detail)

1.  A user provisions a service model configuration via a KPI profile in the Desktop.
    
2.  The user then submits an application, which performs the KPI calculations, to the Spark cluster.  
    
3.  Input data is received by the KPI Cluster In agent as `KDR` UDRs. The agent then transfers the content through Kafka to the Spark Cluster. 
    
4.  The Spark cluster periodically polls the input topic and performs the KPI calculations that are based on the service model and the input data. The polling interval depends on the duration of the Spark batch intervals.
    
5.  When the timestamps of the input data indicate that a configurable time period has elapsed, the Spark cluster sends the calculated KPIs to a dedicated output topic. There is also a separate topic for alarm output. If the service model has been configured to produce immediate alarms, the Spark cluster sends the KPIs that hit an alarm level, within a Spark batch, potentially before their KPI period closes.
    
6.  The data on the output and alarm topics are collected via KPI Cluster Out agents extracts and decodes the KPI data to `KPIAggregatedOutput` UDRs.
    

* * *

This section has the following sections: