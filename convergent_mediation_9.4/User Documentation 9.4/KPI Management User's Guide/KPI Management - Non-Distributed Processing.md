The following scheme demonstrates a KPI Management provisioning and processing scenario.

_Provisioning and processing_

1.  A user provisions a service model configuration directly via a REST interface, or via a KPI profile.
    
2.  Input data is received by the KPI Cluster In agent via `KDR` UDRs. 
    
3.  The KPI Management agent continuously performs the KPI calculations that are based on the service model and the input data. 
    
4.  When the timestamps of the input data indicate that a configurable time period has elapsed, the KPI agent sends the calculated KPIs to the workflow
    

falsetruefalsetruetruetruetruefalse

* * *

This section has the following sections: