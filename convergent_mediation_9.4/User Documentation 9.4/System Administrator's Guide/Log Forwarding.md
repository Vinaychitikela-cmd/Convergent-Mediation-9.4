You can send MediationZone log files to an external log collector by configuring the properties described in this section. All log files generated in MediationZone will be forwarded when log forwarding is enabled, including System, Platform, and EC logs.

The log structure, fields, and severity follow the JSON and RFC5424 specifications and it is a prerequisite to know one of these specifications to use the log forwarding functionality.

The following properties should be added to the `platform configuration` file to forward the logs to the external log collector:

**Properties**

**Description**

**Default Value**

`mz.syslog.logging.enable`

This property is used to enable or disable the logging.

false

`mz.syslog.protocol`

This property defines the protocol to use, either UDP or TCP.

UDP

`mz.syslog.hostname`

This property defines the hostname or IP address of the target log collector.

localhost

`mz.syslog.port`

This property defines the port of the target log collector.

514

`mz.syslog.layouttype`

This property defines the layout type based on the supported specifications. You can select either RFC5424 or JSON.

RFC5424

`mz.syslog.includestacktrace`

This property is used to include a full stack trace in your log messages.

false

`mz.syslog.debuglogfile.enable`

This property is used to generate a debug log file, useful when you need to determine any issues when configuring the log forwarding.

false

`mz.syslog.debuglogfile.filename`

This property defines the name of the debug log file.

syslog-debug.log

`mz.syslog.debuglogfile.filedir`

This property defines the location of the debug log file.

/tmp/syslog

`mz.syslog.debuglogfile.filenum`

This property defines the number of debug log file to be generated.

5

Platform Configuration
----------------------

To enable syslog logging to connect to external log collector.

To set external log collector connection port. For instance, port 5140 is connection port for Fluent-bit

The rest of the properties that are not set explicitly will follow their default value in the tables.

Changes made to the properties above only take effect after platform restarted.

Log Forwarding With Fluent-bit:
-------------------------------

Fluent-bit is one of the external log collector that is widely used by major cloud providers, banks, and companies world-wide. Fluent-bit can read from local files and network devices, and can scrape metrics in the Prometheus format from your server. Furthermore, Fluent Bit supports a vendor-neutral approach, seamlessly integrating with other ecosystems such as Prometheus and OpenTelemetry.

Click [here](https://docs.fluentbit.io/manual/installation/getting-started-with-fluent-bit) to install Fluent-bit for your environment if you have not.

Fluent-bit Configuration File
-----------------------------

Fluent-bit configuration file allows user to configure what kind of data source (input) to read from and where to forward the data to, i.e., data destination (output).

Edit Fluent-bit configuration file with the following contents.

\[OUTPUT\] name syslog match \* host port 514 mode udp syslog\_format rfc5424 syslog\_maxsize 2048 syslog\_severity\_key severity syslog\_facility\_key facility syslog\_hostname\_key host syslog\_appname\_key appname syslog\_procid\_key procid syslog\_msgid\_key msgid syslog\_sd\_key sd syslog\_message\_key message\]\]>

then startup Fluent-bit with configuration file manually

on Linux environment with Systemd, startup Fluent-bit with systemctl

then do a status check, you should see a similar output like this:

Fluent-bit started up manually with these output on the screen

Fluent-bit Outputs
------------------

Fluent-bit can be configured to route collected data to multiples destinations. The fluent-bit configuration file listed in previous section routes collected data to standard output, local file and remote rsyslog server.

Refer to official documentation to know more about [output plugins](https://docs.fluentbit.io/manual/pipeline/outputs) supported by Fluent-bit.

### Standard Output

"14", "time"=>"2024-11-06T11:17:27.926+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="3ff217ee-d18c-45ca-9a3b-7907923e9e26" host="localhost:6790" picoName="platform" severity="Information" type="System"\]", "message"=>"The pico instance platform (platform) at host localhost has connected."}\] \[1\] syslog.0: \[\[1730863047.927000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:17:27.927+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="e3ac6725-23cf-4e56-b483-803e3dfaaf90" host="localhost:6790" severity="Information" type="System"\]", "message"=>"System message: The system started"}\] \[0\] syslog.0: \[\[1730863057.633000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:17:37.633+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="2b4d0683-3a6d-442e-9d45-c5089159d6e0" host="localhost:6790" picoName="platform" severity="Information" type="System"\]", "message"=>"The pico instance ec1 (ec) at host localhost has connected."}\] \[0\] syslog.0: \[\[1730863068.462000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:17:48.462+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="819b616b-504a-42fc-a271-907fa9e801b6" host="localhost:6790" picoName="platform" severity="Information" type="System"\]", "message"=>"The pico instance ec2 (ec) at host localhost has connected."}\] \[0\] syslog.0: \[\[1730863179.066000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:19:39.066+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="9b3191a2-d90b-441e-9602-8a2d99371301" host="localhost:6790" picoName="platform" severity="Information" type="System"\]", "message"=>"The pico instance desktop-0 (desktop) at host 192.168.100.3 has connected."}\] \[1\] syslog.0: \[\[1730863179.085000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:19:39.085+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"User", "extradata"=>"\[3@32473 UUID="3ebb0e90-a3db-40b3-b11a-f7cd23fb6ff1" host="192.168.100.3:52018" severity="Information" type="User" user="mzadmin"\]", "message"=>"mzadmin, Desktop user logged in"}\] \[0\] syslog.0: \[\[1730863752.812000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:29:12.812+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"User", "extradata"=>"\[3@32473 UUID="6e360bcb-fee7-433e-a964-cb3e547786fe" host="diameter-client.digitalroute.com:52018" severity="Information" type="User" user="mzadmin" workflow="perf\_http2\_client\_server.wf\_http2\_server\_perf.workflow\_1"\]", "message"=>"mzadmin, Debug has been enabled on workflow perf\_http2\_client\_server.wf\_http2\_server\_perf.workflow\_1."}\] \[1\] syslog.0: \[\[1730863752.822000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:29:12.822+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"System", "extradata"=>"\[2@32473 UUID="c19103ec-bbe9-48b2-9c79-7f0f03de9727" host="localhost:6790" severity="Information" type="System"\]", "message"=>"System message: Workflow perf\_http2\_client\_server.wf\_http2\_server\_perf.workflow\_1 is being manually started by user: mzadmin"}\] \[2\] syslog.0: \[\[1730863752.823000000, {}\], {"pri"=>"14", "time"=>"2024-11-06T11:29:12.823+08:00", "host"=>"server-host.local", "ident"=>"DRX-9.3.1.0", "pid"=>"3795", "msgid"=>"User", "extradata"=>"\[3@32473 UUID="955166fe-87ac-4ced-8a51-c17888431bd3" host="diameter-client.digitalroute.com:52018" severity="Information" type="User" user="mzadmin" workflow="perf\_http2\_client\_server.wf\_http2\_server\_perf.workflow\_1"\]", "message"=>"mzadmin, Workflow perf\_http2\_client\_server.wf\_http2\_server\_perf.workflow\_1 (1) started."}\]\]\]>

### Local File

### Remote rsyslog Server