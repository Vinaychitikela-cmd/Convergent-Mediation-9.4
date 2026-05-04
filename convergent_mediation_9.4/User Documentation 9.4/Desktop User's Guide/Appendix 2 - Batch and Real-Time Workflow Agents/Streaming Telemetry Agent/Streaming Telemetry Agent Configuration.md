To open the Streaming Telemetry agent configuration dialog from a workflow configuration, do either of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

_Streaming Telemetry processing agent configuration dialog_

**Configuration option**

**Description**

Name

Enter the name of the agent.

**Manage Error Routes**

Error Route

Select the desired error route from the drop-down list.

**TLS Settings**

Enable TLS

Select this check box to enable TLS over HTTP/2.

Security Profile

Select the desired Security Profile holding the necessary credentials.

note

**Note!**  
If you are migrating from an earlier major version of MediationZone 8.x the certificates will be migrated to a new security profile!

**Note!**  
If you are migrating from an earlier major version of MediationZone 8.x the certificates will be migrated to a new security profile!

**Keep Alive Settings**

Enable Keep Alive

Select this checkbox to enable _keepalive_ pings on idle gRPC connections.

Keep Alive Time (s)

The number of seconds the connection can remain idle (no read activity) before a _keepalive_ ping is sent.  
**Default:** 300 seconds

Keep Alive Timeout (s)

The number of seconds to wait for a response after sending a _keepalive_ ping. If no activity is detected within this time, the connection is considered dead.  
**Default:** 10 seconds

Enable Automatic Reconnect

This option is enabled by default. When selected, the agent will automatically attempt to reconnect if a connection is lost. While reconnecting, it sends a warning UDR. If reconnecting ultimately fails, an error UDR is sent.

If this option is disabled, the agent will not try to reconnect and will immediately send an error UDR when the connection is lost.