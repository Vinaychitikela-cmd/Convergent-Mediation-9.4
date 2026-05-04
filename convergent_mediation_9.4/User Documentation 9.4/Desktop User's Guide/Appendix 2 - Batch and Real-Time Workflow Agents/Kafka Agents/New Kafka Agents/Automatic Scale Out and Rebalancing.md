Multiple workflows in the same Workflow configuration can be executed in parallel and collect messages from the same topics, provided that there are several partitions configured for a topic, and the same consumer group is specified. If the number of running workflows changes, the Kafka cluster will automatically trigger rebalancing. You can only have one workflow per partition. If you start more workflows than partitions, the workflows not assigned any partition will run as active standby workflows.

_Multiple identical workflows can collect messages from the same topic._

**Example - Collect Messages from 2 Topics with 3 Configured Partitions**

You want to collect messages from 2 Kafka topics called “example1” and “example2”, which have 3 configured partitions each.

In the Kafka collection agent configuration, you only need to state the names of the topics and the consumer group. The agent will automatically manage the assignment of partitions within the consumer group.

_Kafka collection agent configuration_

You will get the following behavior and debugging in the executing workflows:

*   If only one workflow is started, it will collect messages from all three partitions. The debug output from the collector will look like this:
    

*   If a second workflow is started, an automatic rebalance is triggered, and the first workflow will collect messages from two partitions, and the second from the third partition. The debug output from the collectors of the two workflows will look like this:
    

*   If a third workflow is started, an automatic rebalance is triggered, and each workflow will collect messages from one partition. The debug output from the collectors of the three workflows:
    

*   If a fourth workflow is started, it will not be assigned any partitions since there are no partitions left, and there can be only **one** workflow collecting from **one** partition. The fourth workflow will act as an active standby workflow. If a workflow aborts, a new automatic rebalance is triggered, and the active standby workflow can be used.