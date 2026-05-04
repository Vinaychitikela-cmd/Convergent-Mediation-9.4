This section describes how to create, update, remove, and view pico configurations.

Each pico configuration consists of a set of attributes, including templates, system properties, JVM arguments, and classpaths. When you change these attributes in a configuration, the corresponding pico instance must be restarted.

A configuration may also include "settings" attributes. Unlike e g properties, this type of attribute may contain array values and changes do not require restart of pico instances.

true

Settings
--------

At the time of writing, there are three available settings:

*   `state` - If set to disabled, this pico will not be started by the system command    
    
*   `tags` - Add tags to group pico instances in the mzsh command `system`.
    

Classpaths
----------

The default classpath attributes that are set in the pico configuration of the Platform. Agents that are installed on the system may require that additional classpaths are set in the pico configuration of ECs. 

JVM Arguments
-------------

A number of JVM arguments controlling the memory usage are set in the default template `standard`, which is inherited by all other default templates.

wide1800

 You can add additional JVM arguments in a custom template or override the default values in your pico configurations.

Each of the JVM arguments in the template has unique label. This makes it possible to edit individual JVM arguments via the mzsh command `topo`.

It is highly recommended that you follow this pattern and consistently use the same labels in all configurations. Omitting or mixing labels may lead to unpredictable results. For instance, the following labels are used in the `standard` template.

**Label**

**JVM Argument**

maxDirect

MaxDirectMemorySize

maxMetaspace

maxMetaspace

xms

Xms

`xmx`

`Xmx`

If you set set any of the above JVM arguments in a custom template, but with different labels. Pico instances may start with conflicting JVM arguments.

textwide1800/pico:/obj:config.jvmargs \\ ': \["argument1","argument2"\]'\]\]>

**Example - Setting JVM arguments**

If you have a large block of APL code, for example, 300 lines or more, add the JVM argument `-XX:DontCompileHugeMethods` to pico configurations of ECs. This causes the the JIT compilation to take effect:

textwide1800/pico:/obj:config.jvmargs \\ 'dontCompileHugeMethods:\["-XX:DontCompileHugeMethods"\]'\]\]>

System Properties
-----------------

See System Properties for information about the available system properties.

falsetruefalsetruetruetruetruefalse

* * *

This chapter includes the following sections: