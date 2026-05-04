The Kafka batch collection agent consumes messages from Kafka. A batch will be forwarded when the configured batch size is reached or when the hardcoded timeout of 5 seconds is reached.

*   For topics written transactionally, the agent ensures that only committed messages are read (using the Kafka property _isolation.level=read\_committed_, see [Kafka Documentation](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html#isolation-level)).
    
*   For topics written non-transactionally, the agent reads all messages.
    

note

**Note!**  
The workflow will remain running when all messages have been consumed and will wait for more messages. You can stop the workflow from Desktop, mzsh/mzcli commands, or the operations REST interface. The stop will be delayed for 5 seconds.

**Note!**  
The workflow will remain running when all messages have been consumed and will wait for more messages. You can stop the workflow from Desktop, mzsh/mzcli commands, or the operations REST interface. The stop will be delayed for 5 seconds.

Workflow Example
----------------

A simple workflow with a Kafka batch collection agent can look like this:

_Example workflow with a Kafka batch collection agent_ 

### Workflow Design

Create the workflow with the following agents:

**Agent**

**Configuration**

Kafka

Collects messages from Kafka. Define the size of the files forwarded by the Disk forwarding agent with the **Batch Size** setting.

Encoder

Encodes the data into the format that the files will be forwarded in.

Analysis

Receives `KafkaRecord` UDRs and creates output UDRs based on the contents of the input UDR.

Disk

Creates files. The size of the files is configured in the Kafka collector agent.

### Kafka Collector

Configure the Kafka collector agent to batch up the collected messages in groups of 100.

_Kafka batch collection configuration with Batch Size set to 100_

### Kafka Profile

The Kafka profile defines the broker from which you want to collect data, and you must have created it before you can select it in the **Execution** tab of the **Workflow Properties**.

_Workflow Properties with Kafka profile selected_

### Analysis Agent

Configure the Analysis agent to create the output UDR and then map the contents of the Kafka message. A unique ID is created using the offset from the input UDR.