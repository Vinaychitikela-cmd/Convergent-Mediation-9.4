In preparation for using KPI Management in MediationZone, you need to extract the following scripts:

The scripts are as follows:

*   flush.sh
    
*   kpi\_params.sh
    
*   spark\_common\_param.sh
    
*   start\_master\_workers.sh
    
*   stop.sh
    
*   submit.sh
    

These scripts will be used for different procedures in the KPI Management - Distributed Processing sections.

Preparations before extracting scripts:

A Prerequisite is that Spark, ZooKeeper, and Kafka are installed. Zookeeper and Kafka should be up and running as well. See KPI Management - External Software for more information.

Before running the command to extract the scripts, these parameters need to be set as environment variables as they will be entered into some scripts:

Extracting scripts and KPI app:

1.  Set up your preferred KPI profile.
    
2.  Find the `kpi_spark*.mzp` among the installation files and copy it to where you want to keep your KPI application files.
    
3.  To extract the KPI app after building it run the following command. It extracts the software needed by spark for the KPI app as well as the scripts needed for starting and configuring spark.
    
4.  You will find the new directory mz\_kpiapp that contains all app software.
    
5.  Move the mz\_kpiapp folder and add it to the PATH.
    
6.  Set the environment variable SPARK\_HOME.
    
7.  These extracted scripts, `kpi_params.sh` and `spark_common_params.sh`, are more of examples than a finished configuration so you need to modify the scripts under the bin folder according to your specifications and requirements.
    
    In `kpi_params.sh`, `KAFKA_BROKERS` need to be configured with the hosts and ports of the kafka brokers. For example:
    
    `export KAFKA_BROKERS="192.168.1.100:9092,192.168.1.101:9092,192.168.1.102:9092"`
    
    The username and password for a user with access to the profile is needed to be entered as the property `MZ_PLATFORM_AUTH`, unless the default username and password `mzadmin/dr` is used. The password is encrypted using the mzsh command encryptpassword. The memory settings may need to be altered depending on the expected load, as well as the UI port for the KPI App inside Spark (default 4040).  
    In addition to the addresses and ports of the platform, kafka and zookeeper may need to be updated.
    
    In `spark_common_params.sh`, you may need to change the master host IP and ports if applicable. Edit the `kpiapp/bin/spark_common_param.sh`, so it has the `SPARK_HOME` path.
    
8.  Access the conf-folder of Apache Spark, the **spark-defaults.conf.template** file should be renamed to **spark-defaults.conf** and the following configuration variables and options added:
    
9.  Add this to the `jvmargs` section of the execution context definition for the ec that will run the KPI Management workflows. For example:  
    You can open the configuration by running:  
    `mzsh mzadmin/<password>` `topo open kpi_ec`
    
    Starting KPI
    

note

**Note!**

**Prerequisite**

Before you continue: Spark applications must be configured with a set of Kafka topics that are either shared between multiple applications or dedicated to specific applications. The assigned topics must be created before you submit an application to Spark. Before you can create the topics you must start Kafka and Zookeeper.

An example order of topics are the following:

kpi-input - For sending data to Spark

kpi-output - For spark to write the output to, and thus back to the workflow

kpi-alarm - For errors from Spark

**Note!**

**Prerequisite**

Before you continue: Spark applications must be configured with a set of Kafka topics that are either shared between multiple applications or dedicated to specific applications. The assigned topics must be created before you submit an application to Spark. Before you can create the topics you must start Kafka and Zookeeper.

An example order of topics are the following:

kpi-input - For sending data to Spark

kpi-output - For spark to write the output to, and thus back to the workflow

kpi-alarm - For errors from Spark

10.  Startup Spark cluster, here “kpiapp” is a configurable name:
     
11.  Submit the app:
     
12.  You should now be able to see workers, and executors: