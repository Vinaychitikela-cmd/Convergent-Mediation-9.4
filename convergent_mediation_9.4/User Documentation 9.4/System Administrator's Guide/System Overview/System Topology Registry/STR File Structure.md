This section describes the file structure of the master repository in STR, i.e., `MZ_HOME/common/config/cell/default/master`.

_STR structure - Master repository_

Files in the STR contain configurations that are represented in HOCON format. 

**Example - Pico configuration in STR**

text

HOCON also supports a "flat" format that you can use with _properties_, a type of attribute that you can set to control the behavior of pico instances in the STR :

text

client.conf
===========

The file `client.conf` contains custom default values for Desktop properties and JVM arguments. These values are set for all connected Desktop instances. You may override the default properties in the Desktop launcher.

default.conf
============

The file default.conf contains the installed default values for Desktop properties and JVM arguments. Though it is possible to edit this file, it is recommended that you add set custom default in `client.conf`, since the contents may be overwritten by MediationZone at any time. 

cell.conf
=========

The file `cell.conf` contains properties that are common to the Platform and ECs. 

text

standard.conf
=============

The file `standard.conf` contains predefined service definitions that are required by the system. You can override the properties in this file by updating `custom.conf`.

text { config { #properties... } start-after=\[service1,...,service n\] template="1/standard/basic" }\]\]>

templates/<template name space>/picos/<template name>.conf
==========================================================

The files in the `templates` directory contain Pico configuration templates. The subfolder `mz` contains preconfigured templates that should not be edited: 

*   `standard-ec`
    
*   `standard-platform`
    
*   `standard` (base template for all pico types)
    

note

**Note!**  
The name of the parent directory, for example, `mz`, indicates a namespace that you must use when you reference the template in a pico configuration.

**Note!**  
The name of the parent directory, for example, `mz`, indicates a namespace that you must use when you reference the template in a pico configuration.

Though it is possible to edit these files, it is recommended that you add custom templates in separate files and subdirectories, since the contents in `mz` may be overwritten by MediationZone at any time. 

**Example - Pico Configuration Template**

text

<pico name>.conf
================

Each pico configuration is stored in a separate file with the suffix `.conf`, e g `platform.conf` or `ec1.conf`. The configuration includes template references, classpaths, JVM arguments, and properties. When you change these attributes in a configuration, the corresponding Pico instance must be restarted. Properties that are set in <pico name>`.conf` override properties in `container.conf` and `cell.conf`. 

A configuration may also include "settings" attributes. Unlike e g properties, this type of attribute may contain array values, and changes do not require the restart of Pico instances.

File contents:

INLINEtext.