The embedded HA Monitor Server in each pico instance is responsible for providing information about its availability.

To configure the HA Monitor Server, you must set the system properties that are described in section High Availability. These properties control e g the listening port (HA port), interface to bind, and various threshold levels. To use the HA Monitor server, you must set the property `mz.ha.enabled` to true in each pico configuration.

:/pico:/val:config.properties.mz.ha.enabled true\]\]>

  

### Example -Enabling HA Monitor Server

`$ mzsh topo set topo://container:main1/pico:platform/val:config.properties.mz.ha.enabled true`

`$ mzsh topo set topo://container:main1/pico:ec1/val:config.properties.mz.ha.enabled true`

The HA Monitor Server is accessed via `ha.jar`, which is referenced by the HA script `monitor`.

Additional scripts are available to start and stop pico instances based on the result of the monitor script.

The scripts take the following arguments and must be known by the CMS or other entity that calls the HA scripts:

*   JAVA\_HOME at the monitored hosts
    
*   MZ\_HOME of containers
    
*   HA ports of pico instances
    

  

_The HA script interface with the HA Monitor Server_

  

The `monitor` script interfaces the HA Monitor Server of a pico instance. By default, the scripts uses the following exit codes:

*   100  - `ha.jar` error returned non-zero value, indicating failed instance
    
*   110 - `ha.jar` returned 0 (zero), indicating healthy instance
    

Extracting the HA Scripts
=========================

The scripts files are stored in file in `MZ_HOME/ha`. Run the following command to extract the files:

text

Using the HA Scripts
====================

This is the communication between the HA Monitor Server and the CMS in detail:

1.  The CMS executes the `monitor` script. 
    
    text <$MZ\_HOME> \[host\] \[sec\_timeout\] \[debug\]\]\]>
    
    The `username` argument is included for use in modified monitor scripts. 
    
    By default, the `host` argument is omitted, this will cause the HA Client to connect to localhost.
    
    Use the optional argument `sec_timeout` to specify a timeout threshold, for the response from the HA Monitor Server. For additional debug information on stdout add the argument `debug`. 
    
      
    
2.  The `monitor` script calls the HA Client to pull the HA monitor server for information about the pico instance. 
    
    text&1 ...\]\]>
    
      
    
3.  The monitor script uses the status from `ha.jar` to return the appropriate exit code to the CMS.
    
    text
    
      
    
4.  The CMS acts upon this information. In case of failure (indicated by exit code), the `offline` scripts followed by the `clean` script should be executed. 
    
    text <$MZ\_HOME> mzadmin ... $ ./clean <$JAVA\_HOME> <$MZ\_HOME> mzadmin ...\]\]>
    
    The `offline` script is used to gracefully stop the pico instances. It must be executed when the Platform availability evaluation fails.
    
    The `clean` script is used to terminate the pico instances immediately and should always be used if the `offline` script fails.  
    
      
    
5.  The CMS executes the `online` script to start a new pico instance, e g in a different container.
    
    text <$MZ\_HOME> mzadmin ...\]\]>
    
      
    

### Note!

The provided scripts should be seen as templates that must be modified for different types of CMS products.

Consider the following when adjusting the scripts:

*   Measure the response time from the HA Monitor Servers for different load conditions to be able to distinguish between unavailable and heavily loaded pico instances.
    
*   When starting a failed EC, scheduled workflows will be executed according to the schedule.
    

The HA Monitor Server Interface
===============================

You can communicate with a HA Monitor Server via telnet. The following commands are supported:

Command

Description

`help`

Lists the available commands

`ping <pico_name>`

Checks the pico client(s) for availability.

`quit`

Closes the connection

`exit`

Closes the connection