The Platform, ECs and SCs can host services that workflows, running in ECs, can share. 

The system default values for standard services are specified in `standard.conf`. 

Standard Service

Description

_storage-dispatcher_

This service runs on the Platform and is required for database handling.

_aeron-media_

This service may run on an EC or an SC and is required for aeron message transport. By default, no SC is specified and the service will be started on the EC where it is invoked.

Services that are frequently configured to meet the requirements of specific use cases are referred to as custom services. You can configure these services in the file `custom.conf`.  You can also use this file to override the values of properties in `standard.conf`.

If you set the property `install.str.config-script` to `scripts/str-templates/basic.sh` in `install.xml` during the installation, the following custom services will be available in `custom.conf`:

Custom Service

Description

_kafka_

Required by Kafka agents and KPI Management

_zookeeper_

Required by Kafka agents and KPI Management

Each service has a unique set of properties. For instance, the method of specifying the required SCs are different for the services `kafka` and `zookeeper`.

### Example - Specifying required SCs

The `kafka` service directly references a number of SCs, which are assigned a unique broker id.

text

Similar to the kafka service, the zookeeper service directly references the required SCs.

text

  

For further information about properties that are available for each respective service, see the relevant sections in the user documentation.

  

falsetruefalsetruetruetruetruefalse

This chapter includes the following sections: