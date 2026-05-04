Use the provided scripts stop.sh and start.sh to redeploy the Spark workers. This is required after you have updated the number of worker nodes in the spark cluster. increased or decreased the number of slave Service Contexts that are available to the `spark` service.

**Example - Redeploying the Spark workers**

text

When you change the number of spark slaves, you may also want to update the property `spark.default.parallellism` in the service configuration. This is to optimize the performance of the Spark cluster. However, for the change in the Spark configuration to become effective, you must restart the cluster and submit the spark application. See KPI Management - External Software for more information about `spark.default.parallellism`.

If the Spark UI indicates that a worker has the status "DEAD", you must restart the cluster.

note

**Note!**

It is not recommended to run more than one Spark worker per host. The command above will only restart one worker per host.

**Note!**

It is not recommended to run more than one Spark worker per host. The command above will only restart one worker per host.