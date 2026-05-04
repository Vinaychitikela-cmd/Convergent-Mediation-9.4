Update existing configurations by manually editing the pico configuration file (<pico name>.conf) or use the `mzsh topo set` command. If you want to make changes for a set of pico configurations, you can do so by using templates. 

Attributes, i e properties, that that are set on container level (in `container.conf`) or cell level (`cell.conf`) are inherited by pico configurations. 

Pico Level Attributes
=====================

Run the following commands to add or update an attribute of a pico configuration in a container.

textEclipse/pico:/val: \]\]>

  

Example - Updating a system property

  

textEclipse

  

Run the following command to add or update an object that contains one or more attributes.

textEclipse/pico:/obj: ''\]\]>

The `<config>` argument may contain a key-value pair that specifies a template or a pico configuration in HOCON format.

Example - Updating a pico object

  

textEclipse

  

Container Level Attributes
==========================

Run the following command to add or update an attribute on container level.

textEclipse/val: \]\]>

Run the following command to add or update an object that contains one or more attributes.

textEclipse/obj: ''\]\]>

  

You cannot add JVM arguments or classpaths on the container level. If you need to add JVM arguments that are applied to all pico processes, it is recommended that you do so by using templates.

Cell Level Attributes
=====================

Run the following commands to add or update an attribute on cell level.

textEclipse \]\]>

Run the following commands to add or update an object that contains one or more attributes.

textEclipse ''\]\]>

  

You cannot add JVM arguments or classpaths on the cell level. If you need to add JVM arguments or classpaths that are applied to all pico processes, it is recommended that you do so by using templates.

Desktop Attributes
==================

Run the following commands to add or update a custom default attribute for Desktop instances.

\]\]>

Run the following commands to add or update an object that contains one or more attributes.

''\]\]>

  

Example - Updating default JVM arguments

  

textEclipse