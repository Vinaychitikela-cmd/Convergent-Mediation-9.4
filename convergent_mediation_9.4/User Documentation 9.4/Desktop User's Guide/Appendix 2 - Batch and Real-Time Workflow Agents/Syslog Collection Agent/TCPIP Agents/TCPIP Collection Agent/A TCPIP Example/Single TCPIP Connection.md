This page describes the configuration and behavior of a workflow that supports a single TCP/IP connection.

To allow only one TCP/IP session at a time, make sure the **Allow Multiple Connections** checkbox is disabled in the TCP/IP Collection agent. If a new connection attempt is made while a session is already active, the new connection will be rejected.

The TCP/IP Collection Agent
---------------------------

To enable reply messages, select **Send Response** in the agent’s configuration window. Add an Analysis agent to the workflow and connect it to the TCP/IP agent. To create a response route, drag and drop in the opposite direction.

An Ultra format must be defined for decoding incoming data. No format is required for the response, as it will be sent as a bytearray from the Analysis agent.

_TCP/IP agent configuration_

The Analysis Agent
------------------

The Analysis agent validates the incoming records and sends the response. If the field `duration` is less than or equal to zero, the UDR is discarded and the field `anum`, in the form of a bytearray, is sent back as a response. All other UDRs are routed to the next agent in turn, and instead, a sequence number is sent as a response.

noted6c9e010-aedf-42a5-ae5f-3087592f41ed

**Note!**  
Note the use of the `synchronized` keyword. Updating a global variable within a real-time workflow must be done within a `synchronized` function to ensure consistency between threads. By default, a real-time workflow utilizes several threads.

**Note!**  
Note the use of the `synchronized` keyword. Updating a global variable within a real-time workflow must be done within a `synchronized` function to ensure consistency between threads. By default, a real-time workflow utilizes several threads.

wide1800