This section describes the GTP' LGU Collection agent. This is a collection agent for real-time workflow configurations.

The GTP' LGU Collection agent collects messages and datagrams of the charging protocol of type GTP' from GSM agents. By collecting this information, the GTP' LGU Collection agent lets the platform act as a Charging Gateway device, providing Charging Gateway Functionality (CGF) within UMTS/GPRS networks.

The GTP' LGU Collection agent awaits initialization from the GSN nodes of types SGSN and GGSN. When initiated, the agent interacts with the nodes over the Datagram Protocol (UDP).

In case of failure, the GTP' LGU Collection agent can be configured to notify the GSN nodes to route the incoming data to another host. An alternative configuration is to set up a second and identical workflow on a separate Execution Context (EC).

The agent counts the received requests and publishes those values as MIM values. Those MIM values can also be viewed from the command line tool with the `wfcommand printcounters` command.

The GTP' LGU Collection agent supports IPv4 and IPv6 environments.

Interaction Scenario
--------------------

The following scheme demonstrates the message and data transfer between the GSN nodes and the GTP' LGU Collection agent:

1.  When started, the GTP' LGU Collection agent sends a _Node Alive Request_ message to all configured GSN nodes.
    
2.  The GTP' LGU Collection agent awaits a _Node Alive Response_ and transmits _Node Alive Request_ repeatedly, according to the Advanced tab settings. For further information, see the Advanced Tab in GTP' LGU Collection Agent Configuration.
    
3.  After a successful _Node Alive Response,_ the GSN node starts to transmit _Data Record Transfer Requests_ to the agent. When a request is collected, the agent replies with a _Data Record Transfer Response_ message.
    
4.  When the GTP' LGU Collection agent receives an _Echo Request_ message from a GSN node, it emits a GTPEchoRequestUDR to the workflow. The UDR contains the IP address, port of the connected GSN node, and timestamp (sent time) of the _Echo Request_ message.
    
5.  When the workflow is stopped, it stops immediately by default. However, if you want _Redirection Request_ messages to be sent to all configured GSN nodes when stopping the workflow, you can select the **Redirection Request** checkbox in the Miscellaneous tab in the Configuration dialog of the GTP' LGU Collection agent. The workflow then waits for a _Redirection Response_ message from each of the GSN nodes before stopping. If the **Max Wait for a Response (sec)** value is exceeded, the workflow stops, regardless of whether _Redirection Response_ messages from the GSN nodes have been received or not.
    

* * *

falsetruefalsetruetruetruefalsetrue

The section has the following subsections: