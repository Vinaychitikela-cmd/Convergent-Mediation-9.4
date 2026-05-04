Run the following command to create a new service configuration.  
`$ mzsh topo set services:custom/obj:<service_name>.<instance> <conf>`

The `<config>` argument may contain a key-value pair that specifies a template or a service configuration in HOCON format.

Example - Creating a new pico configuration based on a template

  

textEclipse

  

  

Example - Creating service configuration in HOCON format

  

textEclipse

  

  

Updating Service Configurations

Run the following command to add or update an attribute of a service configuration.  
`$ mzsh topo set topo://services:custom/val:<attribute> <value>`

Example - Updating a service attribute

  

textEclipse

  

  

Example - Updating a service object

  

textEclipse

  

Removing Service Configurations

Run the following command to remove a service.  
`$ mzsh topo unset topo://services:custom/obj:<service>`

Example - Removing a pico configuration

  

textEclipse

  

Viewing Service Configurations
==============================

Run the following command to view one or more service configurations.

`mzsh topo get <path>`

Example - Viewing a service configuration using a full path

  

textEclipse

  

  

Example - Viewing all custom service configurations

  

textEclipse

  

  

Example - Viewing all standard service configurations

  

textEclipse