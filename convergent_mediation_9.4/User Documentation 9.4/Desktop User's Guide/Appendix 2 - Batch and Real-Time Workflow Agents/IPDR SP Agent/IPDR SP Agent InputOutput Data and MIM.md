Input/Output Data
=================

The Input/Output data is the type of data an agent expects and delivers.

The IPDR SP agent expects and produces IPDR UDRs of type:

*   Data
    
*   TemplateData
    
*   SAMIS
    
*   SAMIS\_TYPE\_1
    
*   SAMIS\_TYPE\_2
    

  See IPDR SP UDRs for further information.

MIM
===

MIMtrue

Publishes
---------

IPDR SP agent MIM values are formatted into a map of `<IPaddress;port;session, long/string>`. As the IPDR SP agent may contain multiple connection details at any time, the MIM values will have each connection mapped into it and each will have their own specific MIM value.

An example for an IPDR SP agent with 3 connection details would be:

Throughput Per Second: {10.60.10.136;4741;0, 2000, 10.60.10.136;4740;0, 2000, 192.168.56.101;4737;0, 0}

notedde6ff65-f222-4389-9579-34d5a90a9293

**Note!**

The statistical counts of MIM parameters for the table below related to Messages Sent, Messages Received, and Messages Discarded are associated to each TCP/IP connection. Example:

Scenario 1:

1 TCP/IP connection for 1 Session Id (10 Data Sequence Number)  
DATA Messages Received = 10

Scenario 2:

1 TCP/IP connection for 2 Session Id (10 Data Sequence Number for each session)  
DATA Messages Received = 20

**Note!**

The statistical counts of MIM parameters for the table below related to Messages Sent, Messages Received, and Messages Discarded are associated to each TCP/IP connection. Example:

Scenario 1:

1 TCP/IP connection for 1 Session Id (10 Data Sequence Number)  
DATA Messages Received = 10

Scenario 2:

1 TCP/IP connection for 2 Session Id (10 Data Sequence Number for each session)  
DATA Messages Received = 20

**MIM Parameter**

**Description**

Average DATA\_ACKNOWLEDGE Response Time

This MIM parameter contains information about the average time (in seconds) of the DATA\_ACKNOWLEDGE response from the exporter.

`Average DATA_ACKNOWLEDGE Response Time` is of the `map<string,float>` type and is defined as a global MIM context type.

CONNECT Messages Sent

This MIM parameter contains the number of CONNECT messages sent.

`CONNECT Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

CONNECT\_RESPONSE Messages Received

This MIM parameter contains the number of CONNECT\_RESPONSE messages received.

`CONNECT_RESPONSE Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

Connections Status

This MIM parameter contains information about the connection status with the exporter.

`Connections Status` is of the `map<string,string>` type and is defined as a global MIM context type.

DATA Messages Discarded

This MIM parameter contains the number of DATA messages discarded.

`DATA Messages Discarded` is of the `map<string,long>` type and is defined as a global MIM context type.

DATA Messages Received

This MIM parameter contains the number of DATA messages received.

`DATA Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

DATA Messages Received Duplicates

This MIM parameter contains the number of DATA messages received duplicates.

`DATA Messages Received Duplicates` is of the `map<string,long>` type and is defined as a global MIM context type.

DATA Messages Received out-of-sequence

This MIM parameter contains the number of DATA Messages Received out-of-sequence.

`DATA Messages Received out-of-sequence` is of the `map<string,long>` type and is defined as a global MIM context type.

DATA\_ACKNOWLEDGE Messages Sent

This MIM parameter contains the number of DATA\_ACKNOWLEDGE messages sent.

`DATA_ACKNOWLEDGE Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

DISCONNECT Messages Received

This MIM parameter contains the number of DISCONNECT messages received.

  `DISCONNECT Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

DISCONNECT Messages Sent

This MIM parameter contains the number of DISCONNECT messages sent.

`Average DATA_ACKNOWLEDGE Response Time` is of the `map<string,long>` type and is defined as a global MIM context type.

DOCSIS 3.0 SAMIS\_TYPE\_1 Records Received

This MIM parameter contains the number of DOCSIS 3.0 SAMIS\_TYPE\_1 records received.

`DOCSIS 3.0 SAMIS_TYPE_1 Records Received` is of the `map<string,long>` type and is defined as a global MIM context type.

ERROR Messages Received

This MIM parameter contains the number of ERROR messages received.

`ERROR Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

ERROR Messages Sent

This MIM parameter contains the number of ERROR messages sent.

`ERROR Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

FINAL\_TEMPLATE\_DATA\_ACK Messages Sent

This MIM parameter contains the number of FINAL\_TEMPLATE\_DATA\_ACK messages sent.

`FINAL_TEMPLATE_DATA_ACK Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

FLOW\_START Messages Sent

This MIM parameter contains the number of FLOW\_START messages sent.

`FLOW_START Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

FLOW\_STOP Messages Sent

This MIM parameter contains the number of FLOW\_STOP messages sent.

`FLOW_STOP Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

GET\_SESSIONS Messages Sent

This MIM parameter contains the number of GET\_SESSIONS messages sent.

`GET_SESSIONS Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

GET\_SESSIONS\_RESPONSE Messages Received

This MIM parameter contains the number of GET\_SESSIONS\_RESPONSE messages received.

`GET_SESSIONS_RESPONSE Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

KEEP\_ALIVE Messages Received

This MIM parameter contains the number of KEEP\_ALIVE messages received.

`KEEP_ALIVE Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

KEEP\_ALIVE Messages Sent

This MIM parameter contains the number of KEEP\_ALIVE messages sent.

 `KEEP_ALIVE Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

Last DSN Acked

This MIM parameter contains information about the last DSN acked.

`Last DSN Acked` is of the `map<string,long>` type and is defined as a global MIM context type.

Last DSN Received

This MIM parameter contains information about the last DSN received.

`Last DSN Received` is of the `map<string,long>` type and is defined as a global MIM context type.

MODIFY\_TEMPLATE Messages Sent

This MIM parameter contains the number of MODIFY\_TEMPLATE messages sent.

`MODIFY_TEMPLATE Messages Sent` is of the `map<string,long>` type and is defined as a global MIM context type.

MODIFY\_TEMPLATE\_RESPONSE Messages Received

This MIM parameter contains the number of MODIFY\_TEMPLATE\_RESPONSE messages received.

`MODIFY_TEMPLATE_RESPONSE Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

SESSION\_START Messages Received

This MIM parameter contains the number of SESSION\_START messages received.

`SESSION_START Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

SESSION\_STOP Messages Received

This MIM parameter contains the number of SESSION\_STOP messages received.

`SESSION_STOP Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

TEMPLATE\_DATA Messages Received

This MIM parameter contains the number of TEMPLATE\_DATA messages received.

`TEMPLATE_DATA Messages Received` is of the `map<string,long>` type and is defined as a global MIM context type.

Throughput Per Second

This MIM parameter contains information about the Throughput per second of the agent

`Throughput Per Second` is of the `map<string,long>` type and is defined as a global MIM context type.

Accesses
--------

The agent does not itself access any MIM resources.