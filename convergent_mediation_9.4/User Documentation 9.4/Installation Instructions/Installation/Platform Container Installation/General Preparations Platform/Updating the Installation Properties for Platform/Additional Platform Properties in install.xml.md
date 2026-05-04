This page contains additional sets of platform related properties described below in the `install.xml` file. The properties are described in the order they appear in the `install.xml` file.

truetruetruetruetruetruetruetrue

The properties are categorized as follows:

11falsenonelistfalse

General Database Properties
===========================

**Property**

**Description**

_mz.jdbc.type_

Default value: `derby`

This property specifies the platform database you want to use.

The supported options are `derby`, `oracle`, `postgresql`, or `saphana`.

_mz.jdbc.user_

Default value: `mzadmin`

This property is also used as a database schema.

This property specifies the username of the database that the platform will use during runtime.

_mz.jdbc.password_

Default value: `mz`

This property specifies the password of the jdbc user.

The password can be changed at a later stage. For further information about changing the database password, see Changing Database Password in the System Administrator's Guide .

_mz.jdbc.url_

Default value: `""`

This property can be used to explicitly specify the JDBC URL. If it is not specified, it is calculated based on the other database parameters described above.

3pp Properties
==============

**Property**

**Description**

_mz.3pp.dir_

Default value: `/opt/3pp`

This property specifies the directory where to store 3pp files required by various parts of the system, such as jar files for Oracle, the SAP RFC agent, the SAP JCo agent, the SAP CC agents, the JMS agents, Data Veracity, the Kafka profile, and the various DB connectors.

The files are moved to the `$MZ_HOME/3pp` directory during installation.

note

**Note!**

Ensure that the directory specified for this property is located outside of `MZ_HOME` during installation.

**Note!**

Ensure that the directory specified for this property is located outside of `MZ_HOME` during installation.

Common Properties
=================

**Property**

**Description**

_pico.rcp.platform.host_

Default value: `""`

Example value: 192.168.0.190

This property specifies the IP address or the hostname of the Platform to be used by other pico instances such as Execution Contexts, Service Contexts, or Command Line.

If a failover occurs and you have entered a hostname as the value of this property, the hostname is retrieved from the DNS enabling reconnection. If you have entered a static IP address as the value of this property, reconnection issues may occur after a failover, if the IP address has changed.

_pico.rcp.platform.port_

Default value: `6790`

This property specifies the port for connecting the Execution Contexts to the Platform.

_pico.rcp.server.host_

Default value: `""`

This property specifies the IP address or hostname of the pico instances. It is used to determine the interface that the pico instances must bind to and the IP address/hostname that to use by connecting processes.

If a failover occurs and you have entered a hostname as the value of this property, the hostname is retrieved from the DNS enabling reconnection. If you have entered a static IP address as the value of this property, reconnection issues may occur after a failover, if the IP address has changed.

When the value of this property is left blank, the pico instance binds to all IP addresses of the host. This means that the pico listens for inbound network traffic on all network interfaces, and may attempt to use any local IP address for outbound network traffic.

note

**Note!**

If the host has more than one IP address, this property has to be set with the correct IP address. Make sure to set the property if you use IPv6, or if a high availability environment is configured. See High Availability Properties for information about high availability.

**Note!**

If the host has more than one IP address, this property has to be set with the correct IP address. Make sure to set the property if you use IPv6, or if a high availability environment is configured. See [High Availability Properties](/wiki/spaces/MD94/pages/352086372/High+Availability+Properties) for information about high availability.

_mz.webserver.port_

Default value: `"9000"`

This property specifies the port of the Platform Web Interface. When installing a second MediationZone instance, this port value must be replaced in order to not clash with the first instance.

Config Properties
=================

**Property**

**Description**

_mz.name_

Default value: `DR`

This property specifies the name of the MediationZone deployment. The value set is visible on the Desktop User Interface as the Environment Indicator.

The preferred characters for this property is 'a-z' and '0-9', excluding special characters and spaces.

note

**Note!**

There is no explicit validation logic applied in the `install.xml` for this property. Hence, you will still be able to enter special characters and spaces. There is an internal conversion to replace special characters and spaces with the underscore (\_) whenever this property is used internally as table name or configuration key identifier.

It is not recommended to use special characters or spaces with mz.name but if there is a real need to use it, enclose the value in double quotes to turn the text into a string value.

**Note!**

There is no explicit validation logic applied in the `install.xml` for this property. Hence, you will still be able to enter special characters and spaces. There is an internal conversion to replace special characters and spaces with the underscore (\_) whenever this property is used internally as table name or configuration key identifier.

It is not recommended to use special characters or spaces with mz.name but if there is a real need to use it, enclose the value in double quotes to turn the text into a string value.

Notification Properties
=======================

**Property**

**Description**

_mz.notifier.mailfrom_

Default value: `""`

Example value: `mzadmin@company.com`

This property specifies the sending signature to use for event generated e-mails, presented as a label.

_mz.mailserver.host_

Default value: `""`

Example value: `SMTP.server`

This property specifies the name or IP address of the mail server to use for event generated e-mails.

Execution Context Properties - Not Used in Platform Only Installations
======================================================================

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

This property specifies if the web server for Execution Contexts should be active. _**Only applicable if install.types includes ec.**_

_ec.webserver.port_

Default value: `9090`

This property specifies the port of the EC web server. _**Only applicable if install.types includes ec.**_

note

**Note!**

If you specify multiple ECs, you must provide a comma-separated list of unique port numbers—one for each EC.

**Example:** `9090,9091`

**Note!**

If you specify multiple ECs, you must provide a comma-separated list of unique port numbers—one for each EC.

**Example:** `9090,9091`

Desktop UI Properties
=====================

**Property**

**Description**

_ui.webserver.port_

Default value: `9001`

This property specifies the port of the Desktop interface. _**Only applicable if install.types includes ui.**_