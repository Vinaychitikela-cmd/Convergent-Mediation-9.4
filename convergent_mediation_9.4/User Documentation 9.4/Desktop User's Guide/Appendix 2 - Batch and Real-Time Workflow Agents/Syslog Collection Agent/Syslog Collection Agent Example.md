The example below demonstrates how to extract the contents of a `SyslogMessageUDR`.

_Syslog workflow_

Set the output route from `Syslog_1` to **synchronous** in order to facilitate debugging. This causes the messages to be processed in sequential order. For other purposes, the route should be set to **asynchronous** (default).

**Example - Analysis\_1 APL Code**

text\> sdData) { debug("StructuredData:"); //Get the SD-ELEMENT keys from Structured Data list sdKeys = mapKeys(sdData); //Get the number of SD elements int sdSize = listSize(sdKeys); //Iterate through the SD-ELEMENTs for(int i=0;i element = mapGet(sdData, (string) listGet(sdKeys,0)); //Get the SD-PARAM keys in the SD-ELEMENT list paramKeys = mapKeys(element); //Get the number of SD-PARAMs int paramSize = listSize(paramKeys); //Iterate through the SD-PARAMs for(int j=0;j