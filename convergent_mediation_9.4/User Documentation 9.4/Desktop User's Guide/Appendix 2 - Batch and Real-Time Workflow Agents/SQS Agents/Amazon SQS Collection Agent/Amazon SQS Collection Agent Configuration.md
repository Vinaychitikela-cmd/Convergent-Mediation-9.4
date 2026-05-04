To open the Amazon SQS agent configuration dialog from a workflow configuration, do either of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

**Setting**

**Description**

AWS profile

The AWS connection details as configured in the **Amazon Profile** configuration, see Amazon Profile

Queue name

The name of the queue to collect messages from

Max messages to receive

The maximum number of messages received per request from the SQS queue (range can be set from 1-10)

Poll time (seconds)

The frequency to poll for more data (range can be set from 0-20)

Standard attributes

Defines if the standard attributes will be collected

**All** - collects all standard attributes

**None** - collect no standard attributes

Note that user-defined attributes are always collected

note

**Note!**  
Use the **Test Connection** button to test the connection to Amazon and the availability of the configured queue.

**Note!**  
Use the **Test Connection** button to test the connection to Amazon and the availability of the configured queue.