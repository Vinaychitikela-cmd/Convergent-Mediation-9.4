This page describes how to configure and operate a workflow that supports multiple simultaneous TCP/IP connections.

To support multiple simultaneous TCP/IP sessions, enable the **Allow Multiple Connections** checkbox in the TCP/IP Collection agent. If the maximum number of connections is reached, any new connection attempts will be refused.

The TCP/IP Collection Agent
---------------------------

To allow reply messages, select **Send Response** in the agent’s configuration window. When multiple connections are enabled, an additional connection point appears on the agent, which should be linked to an Analysis agent. You must also define an Ultra format for decoding incoming data, and this format must include the built-in TCP/IP format. See the section below for details.

_TCP/IP agent configuration_

### The Format Definition

The incoming external format must be extended with the `TCPIPUDR` format.

wide1800

The Analysis Agent
------------------

The Analysis agent validates the incoming records and sends the response. If the field `duration` is less than or equal to zero, the UDR is discarded, the field `anum` is inserted into the response field, and the complete UDR is sent back as a response. All other UDRs are routed to the next agent in turn, and a sequence number is inserted into the response field before any routing takes place.

Note the use of the `synchronized` keyword. Updating a global variable within a real-time workflow must be done within a `synchronized` function to ensure consistency between threads. By default, a real-time workflow utilizes several threads.

wide1800