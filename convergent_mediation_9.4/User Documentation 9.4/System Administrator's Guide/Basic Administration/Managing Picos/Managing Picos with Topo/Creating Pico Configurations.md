Create new pico configurations by manually creating a new configuration file in the container (`<pico name>.conf)` or using the `mzsh topo set` command.

Run the following commands to create a new pico configuration.

text/pico: \]\]>

The `<config>` argument may contain a key-value pair that specifies a template or a Pico configuration in HOCON format.

**Example - Creating a new pico configuration based on a template**

text

When the target container is in the local MZ\_HOME, you can add the `local` flag and omit the container name.

**Example - Creating a new pico configuration in the local container**

text

When you specify a pico configuration with multiple attributes, it is recommended that you use multi-line strings. 

**Example - Creating pico configuration in HOCON format**

text

If you do not specify a template, you need to ensure that the pico type is specified in the configuration:

textnote

**Note!**  
It is possible to create identical pico configurations with the same name in multiple containers. However, only one of these can run at a time.

**Note!**  
It is possible to create identical pico configurations with the same name in multiple containers. However, only one of these can run at a time.

When you want to set the value of a property so that it is shared by all Pico instances in a container, you can set it on the container level instead. Similarly, if the value should be shared by all pico instances in all containers, you can set properties on the cell level. 

**Example - Setting a property in a container**

/val:common.pico.tmpdir '${mz.home}/"tmp"'\]\]>

**Example - Setting a property in a cell**

**Note!**

*   Properties in the pico configuration override properties on the container level.
    
*   Properties that are set on the container level override properties on the cell level.
    

For further information about how to set properties on container and cell levels, see Updating Pico Configurations.