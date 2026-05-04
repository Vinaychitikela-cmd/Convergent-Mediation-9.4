To open the SMPP Transmitter agent configuration dialog from a workflow configuration, do either of the following:

*   Double-click the agent icon
    
*   Select the agent icon and click the **Edit** button
    

The configuration dialog has three tabs:

*   SMSC
    
*   ESME
    
*   Connection
    

SMSC Tab
--------

The **SMSC** tab contains configurations related to the SMSC to which the agent will send data.

_SMPP agent configuration - SMSC tab_

**Setting**

**Description**

Remote Host

Enter the IP address or hostname of the SMSC with which the agent will communicate in this field.

Remote Port

Enter the port number on the SMSC with which the agent will communicate in this field.

ESME Tab
--------

The **ESME** tab contains configurations related to the ESME application connected to the SMSC to/from which the agent will send/receive data.

_SMPP agent configuration - ESME tab_

**Setting**

**Description**

System ID

Enter the ID of the ESME system requesting to bind with the SMSC in this field.

Password

Enter the password used by the SMSC to authenticate the ESME in this field.

System Type

Enter the type of ESME system in this field, e g VMS (Voice Mail System), OTA (Over-The-Air Activation System), etc.

Type of Number

Enter the type of number (TON) used in the SME address in this field, e g International, National, Subscriber Number, etc.

Numbering Plan Indicator

Enter the numbering plan indicator (NPI) used in the SME address in this field, e g ISDN, Data, Internet, etc.

Address Range

Enter the range of SME addresses used by the ESME in this field.

note

**Note!**  
For IP addresses, it is only possible to specify a single IP address. A range of IP addresses is not allowed.

**Note!**  
For IP addresses, it is only possible to specify a single IP address. A range of IP addresses is not allowed.

Connection Tab
--------------

_SMPP agent configuration - Connection tab_

**Setting**

**Description**

Reconnect Attempts

Enter the number of reconnect attempts you want to allow in case a connection goes down in this field.

note

**Note!**  
If you use the default setting, 0, in this field, this will mean that the number of reconnect attempts will be infinite, i e maxint.

**Note!**  
If you use the default setting, 0, in this field, this will mean that the number of reconnect attempts will be infinite, i e maxint.

Reconnect Interval

Enter the time interval you want to pass before making a reconnect attempt in this field.

Transaction Timer

Enter the time interval allowed between an SMPP request and the corresponding SMPP response in this field.

Enquire Link Timer

Enter the time interval allowed between operations, after which an SMPP entity should interrogate whether its peer still has an active session in this field. This setting determines how often the enquire\_link operation should be sent.

This timer may be active on either communicating SMPP entity (i.e., SMSC or ESME).

Operations
----------

For the Transmitter agent, the following operation pairs are supported:

*   bind\_transmitter - bind\_transmitter\_resp
    
*   unbind - unbind\_resp
    
*   submit\_sm - submit\_sm\_resp
    
*   enquire\_link - enquire\_link\_resp
    

**Caution!**  
Only one request-response operation pair can be handled simultaneously, which means that a response must be sent for a pending request before the next request can be handled.

note

**Note!**  
The bind and unbind operations only occur when starting/stopping the workflow.

**Note!**  
The bind and unbind operations only occur when starting/stopping the workflow.