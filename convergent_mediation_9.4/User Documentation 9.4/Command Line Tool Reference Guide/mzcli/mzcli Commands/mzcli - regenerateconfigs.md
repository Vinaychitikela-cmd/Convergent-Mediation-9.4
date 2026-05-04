INLINE

When certain areas of MediationZone are upgraded, the existing Ultra formats and other configurations may have to be regenerated or upgraded. This section describes the commands available for doing this. These commands require that the Platform is running.

##### **Usage**

The `regenerateconfigs` command recompiles all configurations. The command should only be used by system administrators with authority to maintain the software.

Options
-------

**Option**

**Description**

\[-ultra\]

This option only recompiles the Ultra formats. In prior releases this command was called regenultra. If the regenerateconfigs command is run without the -ultra option, all configurations are recompiled.