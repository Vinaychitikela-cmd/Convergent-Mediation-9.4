Spark applications must be configured with a set of Kafka topics that are either shared between multiple applications or dedicated to specific applications. The assigned topics must be created before you submit an application to the Spark cluster. Before you can create the topics you must start Zookeeper and Kafka. 

Prerequisites:
--------------

*   Prepare scripts according to  Preparing and Creating Scripts for KPI Management
    

Starting Clusters
-----------------

To start a cluster follow the steps:

1.  Start Zookeeper and Kafka  
    To start Zookeeper, run the following:
    
    `bin/zookeeper-server-start.sh config/zookeeper.properties`  
      
    To start Kafka, run:  
    `bin/kafka-server-start.sh config/server.properties`
    
2.  Create Kafka topics and partitions using the scripts included in the Kafka installation.  
    The names of the topics must correspond to the Spark application configuration.
    

note

**Note!**

In order for the Spark KPI Application to work, the required number of partitions for each topic must be equal to the setting of the property `spark.default.parallelism` in the Spark application configuration.

**Note!**

In order for the Spark KPI Application to work, the required number of partitions for each topic must be equal to the setting of the property `spark.default.parallelism` in the Spark application configuration.

Use a replication factor that is greater than one (1) to make sure that data is replicated between Kafka brokers. This decreases the risk of losing data in case of issues with the brokers. This is how to create topics, assuming the current working directory is the Kafka software folder:

text --bootstrap-server \\ localhost:9092 --partitions \--replication-factor ./bin/kafka-topics.sh --create --topic

\--bootstrap-server \\ localhost:9092 --partitions \--replication-factor ./bin/kafka-topics.sh --create --topic \--bootstrap-server \\ localhost:9092 --partitions \--replication-factor \]\]>

**Example - Creating Kafka Topics**

**Example - Creating Kafka topics, overriding retention settings**

3.  Run the following command to start Spark:  
    `start_master_workers.sh ...`  
    To submit the app to the Spark cluster
    
    `.  Submit the app:`  
        `submit.sh kpiapp ...`
    
4.  You can now confirm the status of the Spark cluster. Open a browser and go to `http://<master host>:8080`.
    

_Spark UI_