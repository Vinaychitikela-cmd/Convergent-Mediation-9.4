The section describes how to resolve hostnames that associated with pico instances in a high availability deployment. For a description of the high availability properties that are used by the HA Monitor Server, see .

Cell Properties
===============

Property

Description

`pico.rcp.platform.host`

On a Platform Container host, the hostname specified in this property must resolve to:

*   Virtual IP address of Platform node
*   Local IP address of Platform node in an OpenStack environment 
*   Local IP address of Platform node in an Amazon Web Services environment

On an Execution Container host, the hostname specified in this property must resolve to:

*   Virtual IP address of Platform node
*   Floating IP address of Platform node in an OpenStack environment
*   Elastic IP address of Platform node in an Amazon Web Services environment  
     

Note!

The Platform hostname must be static.

  

Container Properties
====================

Property

Description

`pico.rcp.server.host`

On a Platform Container host, the hostname specified in this property must resolve to:

*   Virtual IP address of Platform node
*   Local IP address of Platform node in an OpenStack environment
*   Local IP address of Platform node in an Amazon Web Services environment  
     

Note!

The Platform hostname must be static

On an Execution Container host, the hostname specified in this property must resolve to:

*   Virtual IP address of pico node
*   Local IP address of pico node in an OpenStack environment
*   Local IP address of pico node in an Amazon Web Services environment