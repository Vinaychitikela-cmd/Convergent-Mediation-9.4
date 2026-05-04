Set the Execution Container related properties described below in the `install.xml` file. The properties are described in the order they appear in the `install.xml` file.

Common Properties
-----------------

**Property**

**Description**

_pico.rcp.platform.host_

Default value: `""`

Example value: 192.168.0.190

This property specifies the IP address or the hostname of the Platform to be used by other pico instances such as Execution Contexts, Service Contexts, or Command Line.

If a failover occurs and you have entered a hostname as property value, the hostname is retrieved from the DNS enabling reconnection. If you have entered a static IP address as property value, reconnection issues may occur after a failover, if the IP address has changed.

_pico.rcp.platform.port_

Default value: `6790`

This property specifies the port for connecting the Execution Contexts to the Platform.

_pico.rcp.server.host_

Default value: `""`

This property specifies the IP address or hostname of the pico instances. It is used to determine the interface that the pico instances must bind to and the IP address/hostname to be used by connecting processes.

If a failover occurs and you have entered a hostname as property value, the hostname is retrieved from the DNS enabling reconnection. If you have entered a static IP address as property value, reconnection issues may occur after a failover, if the IP address has changed.

When the value of this property is left blank, the pico instance binds to all IP addresses of the host. This means that the pico listens for inbound network traffic on all network interfaces, and may attempt to use any local IP address for outbound network traffic.

note

**Note!**

If the host has more than one IP address, this property has to be set with the correct IP address. Make sure to set the property if you use IPv6, or if a high availability environment is configured. See High Availability Properties for information about high availability.

**Note!**

If the host has more than one IP address, this property has to be set with the correct IP address. Make sure to set the property if you use IPv6, or if a high availability environment is configured. See [High Availability Properties](/wiki/spaces/MD94/pages/352086372/High+Availability+Properties) for information about high availability.

_mz.webserver.port_

Default value: `"9000"`

This property specifies the port for connecting to the Desktop.

Config Properties
-----------------

**Property**

**Description**

_mz.name_

Default value: `DR`

This property specifies the name of the MediationZone deployment.

Execution Context Properties - Not Used in Platform Only Installations
----------------------------------------------------------------------

**Property**

**Description**

_mz.eclist_

Default value: `ec1`

This property specifies the EC(s) to be installed. _**Only applicable if install.types includes ec.**_

To specify multiple ECs, the values should be delimited by comma: `ec1,ec2,ec3`

_ec.backlog.dir_

Default value: `${mz.home}/tmp`

This property specifies the directory where ECs can store their backlogged events. If this parameter is removed, the EC's events are not logged. _**Only applicable if install.types includes ec.**_

_ec.webserver.enabled_

Default value: `true`

This property specifies if the web server of the Execution Contexts should be active. _**Only applicable if install.types includes ec.**_

_ec.webserver.port_

Default value: `9090`

This property specifies the EC web server port. _**Only applicable if install.types includes ec.**_

note

**Note!**

If you specify multiple ECs, you must provide a comma-separated list of unique port numbers—one for each EC.

**Example:** `9090,9091`

**Note!**

If you specify multiple ECs, you must provide a comma-separated list of unique port numbers—one for each EC.

**Example:** `9090,9091`