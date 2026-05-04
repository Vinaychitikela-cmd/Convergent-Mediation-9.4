You can create a KPI model using Creating a Profile and Service Model Using the Model Builder . See Service Model Definition for more information. 

To deploy the new service model:

1.  Stop all KPI Management workflows that will use the service model.
    
2.  Kill Spark applications and associated drivers that will use the service model. See Killing a Spark Application for more information about the Spark UI.
    
3.  Remove the checkpoint directory. The default path is `SPARK_HOME/spark-checkpoint-dir.`
    
4.  Submit the Spark application. See Submitting a Spark Application for further information.
    
5.  Start the KPI Management workflows that will use the service model.