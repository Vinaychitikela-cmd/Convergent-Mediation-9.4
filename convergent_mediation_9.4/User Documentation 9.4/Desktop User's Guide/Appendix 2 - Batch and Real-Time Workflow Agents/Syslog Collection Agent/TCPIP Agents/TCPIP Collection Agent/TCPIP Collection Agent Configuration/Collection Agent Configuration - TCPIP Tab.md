To open the TCP/IP forwarding agent configuration dialog from a workflow configuration, do either of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

_TCP/IP collection agent configuration - TCP/IP tab_

TCP/IP Tab Settings
-------------------

**Setting**

**Description**

Host

The IP address or hostname to which the TCP collector connects. If the host is connected, the port must also be connected. If left empty, the TCP collector connects to all IP addresses available in the system.

note220295fb-da7b-4495-ba39-e0f3af6d4ed0

**Note!**  
This setting can be dynamically updated.

**Note!**  
This setting can be dynamically updated.

Port

The port number from which the data is received. Make sure the port is not used by other applications.

note03cd768c-5cc6-4133-b288-16e84d3fc353

**Note!**  
The port can also be dynamically updated while the agent is running. Double-click the agent in the Workflow Editor in monitor mode and modify it. Save the workflow to trigger the agent to use the new port. For further information about updating agent configurations while a workflow is running, see _Dynamic Update_ in[https://infozone.atlassian.net/wiki/x/yVn9F](https://infozone.atlassian.net/wiki/x/yVn9F).

**Note!**  
The port can also be dynamically updated while the agent is running. Double-click the agent in the Workflow Editor in monitor mode and modify it. Save the workflow to trigger the agent to use the new port. For further information about updating agent configurations while a workflow is running, see _Dynamic Update_ in[https://infozone.atlassian.net/wiki/x/yVn9F](https://infozone.atlassian.net/wiki/x/yVn9F).

Allow Multiple Connections

Select this checkbox to allow several TCP/IP connections simultaneously. If cleared, only one connection is allowed.

Number of Connections Allowed

If **Allow Multiple Connections** is selected, enter a number between 2 and 65000 to specify the number of allowed connections.

Send Response

Select this checkbox to have the collector send a response back to the source. If **Allow Multiple Connections** is selected, the collector expects a UDR extended with the default `TCPIPUDR` as a reply. If the checkbox is cleared, it expects a bytearray.

note659eada7-16d0-4141-b4a1-b2a1e36cd564

**Note!**  
Drag and drop in the opposite direction in the workflow to create a response route between the agents. The TCP/IP agent must be connected to an agent utilizing APL, since responses are created using APL commands.

**Note!**  
Drag and drop in the opposite direction in the workflow to create a response route between the agents. The TCP/IP agent must be connected to an agent utilizing APL, since responses are created using APL commands.

_TCP/IP collector with an input and a response route_

For a description of the differences between single and multiple connections, see \[9.4.2.0\]TCP/IP Example

Send TCPIPStateUDR

Select this checkbox to track the connection state of the client and have the collection agent send a UDR indicating the status of the client connection each time it changes state. See _TCPIPStateUDR_ in \[9.4.2.0\]TCPIP Collection UDR Types

noteb192e124-7358-4d41-af1a-6d3ec842d2c0

**Note!**  
This information is not detected if a client is powered down or if its network cable is removed.

**Note!**  
This information is not detected if a client is powered down or if its network cable is removed.