Add the following environment variables into a login script for the user mzadmin, ensuring the variables are always used. The example values will be used later on in the installation parameters file `install.xml`.

INLINE

**Variable**

**Description**

_MZ\_HOME_

Example value: `/opt/mz`

This environment variable specifies where the MediationZone software is to be installed.

note

**Note!**

The directory must exist and be empty prior to the installation.

**Note!**

The directory must exist and be empty prior to the installation.

_JAVA\_HOME_

Example value: `/opt/jdk/jdk-17.0.2`

This environment variable specifies where the JDK is installed. For example:

\]\]>

_PATH_

The search path must contain the following directories: `$JAVA_HOME/bin:$MZ_HOME/bin`

This environment variable specifies the search path.

**Example - Setting Environment Variables**

textnote

**Note!**

In order for MediationZone to function properly, the following Oracle file needs configuration:

`$ORACLE_HOME/network/admin/listener.ora`

For further information, see Appendix A - Oracle Home Settings.

**Note!**

In order for MediationZone to function properly, the following Oracle file needs configuration:

`$ORACLE_HOME/network/admin/listener.ora`

For further information, see [Appendix A - Oracle Home Settings](/wiki/spaces/MD94/pages/352105556/Appendix+A+-+Oracle+Home+Settings).

note

**Note!**

The installation script only supports using Oracle SID. It does not support using the Oracle service name.

**Note!**

The installation script only supports using Oracle SID. It does not support using the Oracle service name.