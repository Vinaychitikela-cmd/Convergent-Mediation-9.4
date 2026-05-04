This section describes the log related properties that you can set in the STR and the Desktop.

All Pico Types
==============

These properties are applicable to all pico types in the STR.

**Property**

**Description**

_pico.logdateformat_

Default value: `"YYYY-MM-DD"`

This property specifies the date format to be used in the log files.

See [https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/SimpleDateFormat.html](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/SimpleDateFormat.html) for further information.

_pico.log.header_

Default value: " "

This property enables the addition of a header to the log file generated, which indicates which pico, and in which version of MediationZone the log file is generated. To add headers to the log of the pico in which you set this property, set this property to `mz.version-pico`. 

After setting this property you must restart the relevant pico.

_pico.log.level_

Default value: "WARNING"

This property specifies the log level.

The available values for `pico.log.level` are:

*   `ALL`
    
*   `FINEST`
    
*   `FINER`
    
*   `FINE`
    
*   `INFO`
    
*   `WARNING`
    
*   `SEVERE`
    
*   `OFF`
    

note43b72afc-eca3-45e2-b7fe-a9b1339a2d6d

**Note!**

Changing the default log level to INFO, FINE, FINER, FINEST, or ALL, may have a significant impact on performance.

**Note!**

Changing the default log level to INFO, FINE, FINER, FINEST, or ALL, may have a significant impact on performance.

_pico.pid_

Default value: `$MZ_HOME/log/${pico.name}.pid`

This property specifies the directory and filename you want the EC or Platform to write process ID (PID) to. The value after the last forward slash ( / ) will always be the filename.

If this property is not included in the pico configuration, the default directory and filename, $MZ\_HOME/log/${pico.name}.pid will be used.

note5077806b-0a66-4cea-a723-befc5dc041bd

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

_pico.stderr_

Default value: `$MZ_HOME/log/${pico.name}.log`

This property specifies the directory and filename you want the EC or Platform to write standard errors to. The value after the last forward slash ( / ) will always be the filename.

If this property is not included in the pico configuration, the default directory and filename, `$MZ_HOME/log/${pico.name}.log` will be used.

note7bb6eed6-51eb-46c1-989e-dc582f606ef1

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

_pico.stdout_

Default value: `$MZ_HOME/log/${pico.name}.log`

This property specifies the directory and filename you want the EC or Platform to write standard output to. The value after the last forward slash ( / ) will always be the filename.

If this property is not included in the pico configuration, the default directory and filename, `$MZ_HOME/log/${pico.name}.log` will be used.

note1d2ade86-1f4f-40e9-9419-75cefadae2b4

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

**Note!**

If you are using your own directory and have several ECs, you will have to manually create the directory for each EC.

_log4j.configurationFile_

Default value: `$MZ_HOME/etc/log4j2.xml`

This property specifies the location of log4j2 configuration file.

If this property is not included in the pico configuration, the default directory, $MZ\_HOME/etc/log4j2.xml will be used.

note8d8ef25f-2b7c-4581-a5d3-4b04d4a298d7

**Note!**

If using several ECs, a directory has to be added for each EC.

**Note!**

If using several ECs, a directory has to be added for each EC.

log4j APL Logs - Platform
=========================

The Platform property `mz.logging.refreshinterval` defines how often log4j APL logs are updated. It is set to 1000 ms by default. For further information about log4j APL logs, see log4j APL Logging Configurations.