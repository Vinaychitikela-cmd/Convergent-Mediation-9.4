IBM MQ Collection agent jar file
--------------------------------

The following jar files are required by the IBM MQ collection agent:

com.ibm.mq.allclient-x.x.x.x.jar

The classpath for the jar file is specified for each configuration file for each EC. For example:

text\]\]>note

**Note!**  
You can download the jar file from [https://mvnrepository.com/artifact/com.ibm.mq/com.ibm.mq.allclient](https://mvnrepository.com/artifact/com.ibm.mq/com.ibm.mq.allclient). We recommend using the jar version relevant to the MQ service that you are using.

**Note!**  
You can download the jar file from [https://mvnrepository.com/artifact/com.ibm.mq/com.ibm.mq.allclient](https://mvnrepository.com/artifact/com.ibm.mq/com.ibm.mq.allclient). We recommend using the jar version relevant to the MQ service that you are using.

For further information on how to update a Pico configuration, see Updating Pico Configurations.

After the classpath is set, the jar file should be manually distributed to be in place when the ECs are started.