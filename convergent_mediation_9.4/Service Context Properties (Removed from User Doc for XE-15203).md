This section describes the different properties that you can use in the STR to configure SCs.

**Property**

**Description**

_mz.servicehost.port.range_

This property determines the port range for each SC. MediationZone will bind to ports in the provided ranges. The values must not overlap for SCs that running on the same host.

_mz.servicehost.natures_

This property contains one or more service specific identifiers that sets behaviors of the the SC. These behaviors, referred to as natures, are required by the services to function.

_mz.servicehost.address_

This property determines the IP address or hostname to expose when starting services. By default, the IP address is the same as that used to connect to the Platform.

_pico.type_

Default value: `""`

This property specifies the type of pico instance and should always be set to `sc`.

If you set the property `install.str.config-script` to `str-template/basic.sh` in `install.xml` during the installation`,` the following SCs will be available in STR.

**SC**

**Default Values**

**Typical Use**

_sc1_

`mz.servicehost.port.range: 5501-5550`   
`mz.servicehost.natures: default,c1`  
`mz.servicehost.address:`

Kafka

_sc2_

`mz.servicehost.port.range: 5551-5600`   
`mz.servicehost.natures: default,c2`  
`mz.servicehost.address:`

Kafka

_sc3_

`mz.servicehost.port.range: 5601-5650`   
`mz.servicehost.natures: default,c3`  
`mz.servicehost.address:`

Kafka

_zk1_

`mz.servicehost.port.range: 5651-5700`   
`mz.servicehost.natures: coordination,c4`  
`mz.servicehost.address:`

ZooKeeper

_zk2_

`mz.servicehost.port.range: 5701-5750`   
`mz.servicehost.natures: coordination,c5`  
`mz.servicehost.address:`

ZooKeeper

_zk3_

`mz.servicehost.port.range: 5751-5800`   
`mz.servicehost.natures: coordination,c6`  
`mz.servicehost.address:`

ZooKeeper