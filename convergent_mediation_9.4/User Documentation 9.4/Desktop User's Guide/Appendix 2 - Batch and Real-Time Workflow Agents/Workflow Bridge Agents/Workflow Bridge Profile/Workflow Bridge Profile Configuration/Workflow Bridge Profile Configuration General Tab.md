The  **General** tab is displayed by default when creating or opening a Workflow Bridge profile.

Workflow Bridge Profile configuration - General tab

**Configuration setting**

**Description**

Send Reply Over Bridge

Select this checkbox if the Collection workflow must send a reply back to the Forwarding workflow each time a `ConsumeCycleUDR` has been received. If this is not checked, only `ConsumeCycleUDRs` with a `wfbActionUDR` will be sent back.

note

**Note!**  
This only applies to the ConsumeCycleUDR, since the WorkflowState UDRs must always be acknowledged.

There is no timeout handling for outstanding `ConsumeCycleUDR`s requests in the forwarding agent; it must be handled in the Workflow logic if required.

**Note!**  
This only applies to the ConsumeCycleUDR, since the WorkflowState UDRs must always be acknowledged.

There is no timeout handling for outstanding `ConsumeCycleUDR`s requests in the forwarding agent; it must be handled in the Workflow logic if required.

Force Serialization

This option is enabled by default and applies to situations where the Workflows are running on the same EC. You can disable it to increase performance if you are certain that no configurations will be changed during the execution of these Workflows.

note

**Note!**  
If this option is disabled, it is strongly recommended to NOT perform any configuration changes while the Workflows are running.

**Note!**  
If this option is disabled, it is strongly recommended to NOT perform any configuration changes while the Workflows are running.

Response Timeout (s)

Enter the time (in seconds) that the Workflow Bridge Forwarding agent will wait for a response for a WorkflowState UDR from the Workflow Bridge Real-time Collection agent. After the specified time, the Workflow Bridge Forwarding agent will time out and abort the workflow. The default value is "60".

Bulk Size

Configure Bulk Size if you want data to be bulked by the Workflow Bridge Forwarding agent before being sent to the collection side.

Enter the number of UDRs that should be bulked. The default value is "0", which means that the bulk functionality will not be used.

Bulk Timeout (ms)

Enter the time (in milliseconds) that the Workflow Bridge Forwarding agent should wait in case the bulk size criteria are not fulfilled. The default value is "0," which is an infinite timeout.

Number of Collectors

If you want to configure broadcasting or load balancing, that is, if you want several different Workflow Bridges collecting workflow instances to be able to receive data from the forwarding workflow, you enter the number of collecting workflows you want to use in this field.

The number of collecting workflows connected to the workflow bridge must not exceed the limit set by this value. In the case of a batch forwarding workflow, it must be started after at least one collector is running, or it will abort. Collecting workflows that are started after the limit has been reached will also abort.

Real-time forwarding workflows do not require any collectors running when started, and the **Number of Collectors** represents an upper limit only.

Validation of this configuration will also be performed.

Transport

Select the transport protocol that you prefer for the best performance: **Aeron**, **TCP**, or **TCP(netty4)**.

note

**Note!**  
If you select Aeron, you cannot use Bulk Size and Bulk Timeout.

**Note!**  
If you select Aeron, you cannot use Bulk Size and Bulk Timeout.

note

**Note!**  
Load balancing is not supported if using the Aeron transport protocol.

**Note!**  
Load balancing is not supported if using the Aeron transport protocol.

If you select **TCP**, Netty version 3 is used. If you select **TCP(netty4)**, netty version 4 is used and you can set the advanced property highThroughput to false (in the Advanced tab) to save CPU usage (at the cost of lower throughput). The default is true.

We recommend performing some test runs with the sort of traffic you will use to check which one gives the best results for throughput and latency. You can switch between Aeron and TCP/IP on a system that is in service, but you must restart the workflow when doing this.

Load Balancing Strategy

Select the **Load Balancing Strategy** for preferred scalability and redundancy.

The Load Balancing Strategy is used if you set the number of collectors to more than 1. There are two strategies:

**Static**: LoadIDs from the UDRs are used to determine how data should be distributed via the workflows. See Workflow Bridge Example Real-Time to Real-Time Scenario with Load Balancing for how to use this.

**Dynamic**: Select to distribute the load over all the available collectors. The LoadID from the UDR is used virtually and is not connected to any hardware at the collecting side. The LoadID settings of the workflows will be ignored during load balancing.

When selecting **Dynamic**, another field called **Virtual Destinations** is displayed. The default setting of the **Virtual Destination** field is 1024. The LoadIDs in the UDR are mapped to virtual destinations distributed evenly on available consumer instances. The LoadIDs set in the Workflow Table are ignored. For instance, if **Virtual Destinations** is set to 1024, the UDR's LoadIDs must be populated with values from 0-1023.

The Workflow Bridge engine will create the number of virtual destinations that you have specified in the LoadID field. If starting another workflow, the virtual destinations will be redistributed evenly between the available workflows.

In most cases, the default setting 1024 of **Virtual Destinations** is sufficient and will work fine. In case you want to change this, it should be set as a number that is a power of two, such as 512, 1024, or 2048. The number of destinations may vary, so make sure the number is set high enough to get a decent distribution.

note

**Note!**  
The **Virtual Destinations** field is only available if you have set **Load Balancing Strategy** to **Dynamic**.

**Note!**  
The **Virtual Destinations** field is only available if you have set **Load Balancing Strategy** to **Dynamic**.

UDR Types

If you enter a UDR type into the list of UDR types then workflows are validated to only allow Workflow Bridge Cycle UDRs, and UDRs of that type, to be sent into the Workflow Bridge Forwarding Agent. Click the **Add** button to select the UDR types. If you leave this field blank any UDR type can be sent to the Workflow Bridge Forwarding Agent. Click the **Remove** button to remove a UDR type.

note

**Note!**  
After a Workflow Bridge profile has been changed and saved, all running workflows that are connected to this profile must be restarted.

**Note!**  
After a Workflow Bridge profile has been changed and saved, all running workflows that are connected to this profile must be restarted.