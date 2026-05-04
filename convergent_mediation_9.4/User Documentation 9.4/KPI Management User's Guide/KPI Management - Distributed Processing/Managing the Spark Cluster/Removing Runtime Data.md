After running a KPI Management system, you may have temporary runtime data at different processing stages in Kafka and in Spark. In some cases you may to remove this data, for example: 

*   To process `KDR` UDRs with timestamps that belong to a closed period. These will normally be discarded. 
    
*   To perform multiple test runs that should generetate identical results.
    
*   To immediately remove data from Kafka topics that cannot be processed, for example after restart of the Spark cluster.
    

note

**Note!**

As prerequisite, the scripts must be prepared according to Preparing and Creating Scripts for KPI Management.

**Note!**

As prerequisite, the scripts must be prepared according to [Preparing and Creating Scripts for KPI Management](/wiki/spaces/MD94/pages/352149045/Preparing+and+Creating+Scripts+for+KPI+Management).

The following steps are required to remove all existing runtime data:

1.  Stop the KPI Management workflows.
    
2.  Stop the Spark cluster.
    
3.  Stop the `kpi-app` and run:
    
4.  Remove data stored by Kafka, Zookeeper, and Spark.
    

note

**Note!**

Calculated KPIs for the current periods will be lost.

**Note!**

Calculated KPIs for the current periods will be lost.

/\*\]\]>

The default checkpoint directory is mz\_kpi`app/data/spark-checkpoint-dir/<spark application name>`.

5.  Start Kafka and Zookeeper.
    
6.  Start Spark
    
    Recreate the Kafka topics that are specified in the service configuration. See Spark, kafka and zookeeper for more information.
    
7.  Run `submit.sh kpiapp` to submit the Spark application(s). See Submitting a Spark Application .
    
8.  Start the KPI Management workflows.