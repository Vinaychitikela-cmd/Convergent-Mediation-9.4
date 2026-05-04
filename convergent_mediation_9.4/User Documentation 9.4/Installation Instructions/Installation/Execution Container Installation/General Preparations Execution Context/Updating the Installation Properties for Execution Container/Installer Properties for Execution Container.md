Set the following properties in `install.xml:`

**Property**

**Description**

_mz.container_

Default value: `""`

Example value: `ec1`

This property specifies an identifier for the installed container. Each container in your system must have a unique identifier.

The typical value of the `mz.container` is the hostname, or a descriptive value for the purpose of the container.

The permitted characters for the container identifier are 'a-z','0-9' and '-'.

_mz.home_

Default value: `/opt/mz`

This property specifies the target directory of the installed container and is automatically set to the environment variable you specified for MZ\_HOME when Setting Environment Variables for Platform.

_install.types_

Default value: `platform,ui,ec`

This property specifies which parts of the system you want to install. For the Execution container installation, you should set this to only ec.

_install.admin.password_

Default value: `dr`

This property specifies the password of the MediationZone administrative user `mzadmin`.

_install.silent.enabled_

Default value: `false`

This property enables or disables silent installation. When set to `true`, the installation proceeds without prompting for user input. If set to `false`, user interaction will be required.

note

**Note!**

If the keystore location, password, or admin password is invalid or do not meet the required criteria, the installation will be aborted.

**Note!**

If the keystore location, password, or admin password is invalid or do not meet the required criteria, the installation will be aborted.

_install.keystore.location_

Default value: `""`

This property specifies the path to an existing keystore file.

note

**Note!**

If `install.silent.enabled` is set to `true`, an existing keystore path _must_ be provided for Execution Context Only installation.

**Note!**

If `install.silent.enabled` is set to `true`, an existing keystore path _must_ be provided for Execution Context Only installation.

_install.keystore.password_

Default value: `""`

This property specifies the password for the keystore. When silent installation is enabled, a valid keystore password is _required_ for the existing keystore.

_install.keystore.alias_

Default value: `""`

This property specifies the alias for the keystore entry. If `install.silent.enabled` is set to `true` and `install.keystore.location` is specified, an alias must be provided.

_install.security_

Default value: `true`

If this property is set as `true`, a valid certificate in a keystore is required for the installation. If it is not already prepared, the installation process will create a new one when prompted. See Network Security for more information.