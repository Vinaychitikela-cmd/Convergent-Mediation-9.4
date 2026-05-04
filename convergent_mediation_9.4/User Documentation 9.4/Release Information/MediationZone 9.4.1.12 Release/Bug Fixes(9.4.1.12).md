This page describes the bug fixes in 9.4.0.0 and consecutive emergency releases.

truetruetruetruetruetruetruetrue

If you have problems viewing the bug fixes, you can download the full PDF here.

**Version**

**Case ID**

**Internal ID**

**Components**

**Summary**

9.4.0.0

XE-8795

Ultra

Ultra Does Not Handle Restrictions For Attributes

**Description**

Restrictions for xml attributes no longer work and the UDR field will get {{any}} type.

**Resolution**

The issue has been fixed.

9.4.0.0

45149 / 47137

XE-8818

MZ Installation

Fully Automatic Installation not Possible

**Description**

During the MZ9 installation, a fully automated process is not possible because the system prompts the user to provide a keystore and update the admin password .

**Resolution**

Support has been added to specify the keystore in install.xml and automate the password change, eliminating the need for manual intervention during installation.

9.4.0.0

40731

XE-9628

MZ Installation

Irrelevant Warning Message Displayed During Installation

**Description**

When running ./setup.sh prepare a number of warning messagages related to the SecurityManager API are displayed, which are not relevant to the user.

**Resolution**

These warning messages have now been suppressed and will not be displayed when running ./setup.sh prepare.

9.4.0.0

41632

XE-10529

Devkit

Not Possible to Open DTK Documentation in Desktop

**Description**

Documentation created for DTK plugins is not reachable in the Desktop, only in the Legacy Desktop.

**Resolution**

Functionality for opening documentation created for DTK plugins in the Desktop has now been implemented.

9.4.0.0

XE-11203

System Log

Updated Default Path for syslog-debug Log File and Improved Configuration Handling

**Description**

The default path for the syslog-debug log file was set to /tmp/syslog/, which caused installation failures on the same machine due to permission issues when different users were involved. Additionally, the syslog-debug file was being created even when the property mz.syslog.debuglogfile.enable was set to false.

**Resolution**

The default path for the syslog-debug log file has been updated to $MZ\_HOME/tmp/syslog, and the syslog-debug file will no longer be created when the property mz.syslog.debuglogfile.enable is set to false.

9.4.0.0

XE-12546

REST API

Incorrect Error Status Codes for Operations REST APIs

**Description**

For Operations REST APIs 404 and 405, the returned error statuses are incorrect.

**Resolution**

This problem has now been fixed and the returned error statuses are correct.

9.4.0.0

XE-12732

Documentation

Missing Workflow Service Documentation Added

**Description**

Documentation for the Workflow Services, Ordered Service, and Supervision Service was missing from the MZ and PE documentation sets.

**Resolution**

Documentation for these services has now been created and added to both the MZ and PE documentation sets.

9.4.0.0

48035

XE-12893

Aggregation

The Aggregation Lock Is Not Always Released When EC Crashes

**Description**

Aggregation using the SQL Storage has problems with aggregation lock handling when connection with the EC is lost. If the workflow does not manage to clean up the lock, then it is not as expected automatically released when the EC has been unregistered or restarted.

**Resolution**

The lock handling has now been fixed so that the SQL Storage follows the same semantics as the File Storage.

9.4.0.0

44676

XE-13508

Workflow UI

Issues with Drawing Routes in Desktop

**Description**

Inconsistent and incorrect workflow route drawing behavior in Desktop.

**Resolution**

Updated the route drawing to provide a smoother route render when agent nodes or control points are moved.

9.4.0.0

44676

XE-13509

Workflow UI

Modifying Workflow Routes Causes the Routes to Become Misplaced

**Description**

Workflow routes saved in Desktop with customized routes are rendered incorrectly.

**Resolution**

This problem has been fixed by adding a start and end point to the routes when the are opened in Desktop for the full route to be drawn properly.

9.4.0.0

44879

XE-13614

Pico

Size of Pico Cache Increases After Upgrade

**Description**

When upgrading, the pico cache folder size becomes larger.

**Resolution**

This problem has been fixed by adding two new properties; mz.picocache.link.use and mz.picocache.link.target.dir, which can be used to control the size of the pico cache folder.

9.4.0.0

XE-13620

MZ Installation

Installation Fails when Using Non-Default Tablespace Values for PostgreSQL

**Description**

Installing MZ with PostgreSQL would fail if custom (non-default) values were set for tablespaces in the install.xml properties install.pg.tb.space.tab and install.pg.tb.space.idx.

**Resolution**

This issue has been resolved. The installer now correctly supports custom tablespace configurations. Users can specify both the tablespace name and storage location using the properties install.pg.tb.space.tab, install.pg.tb.space.tab.location, install.pg.tb.space.idx, install.pg.tb.space.idx.location.

9.4.0.0

44257

XE-13622

Upgrade

Corrupt MZ8 User Data Can Break Upgrade

**Description**

If there are unexpected files and corrupt storage under MZ\_HOME/data/access-control, then this may work fine in MZ8 and be ignored there. However, this information can still break upgrade to MZ9.

**Resolution**

The error handling and robustness of the migration of users and groups have been improved.

9.4.0.0

XE-13885

Audit  
Vaadin

Add/Edit Table Field List not Displayed in Audit Profile

**Description**

Audit Profile's Add/Edit Table field list is not shown due to the window being too small.

**Resolution**

Corrected the window size to take up more screen space.

9.4.0.0

45099

XE-14078

SAP HANA

Importing Database Profiles from MediationZone 8 Causes Errors

**Description**

A working MZ8 database profile export when imported to MZ9 causes error.

**Resolution**

Fixed the issue to include the extra properties added in the connection string.

9.4.0.0

45423

XE-14263

Desktop Launcher

No Warning in Desktop Launcher when an Untrusted Certificate is Used

**Description**

There is no warning message when an untrusted/self-signed certificate is used in the Desktop Launcher.

**Resolution**

There is now a warning icon with a hovering message visible when untrusted/self-signed certificate is used in Desktop Launcher.

9.4.0.0

XE-14362

Azure 3pp

Vulnerability in Netty

**Description**

A vulnerability has been identified in the current version of reactor-netty-http used.

**Resolution**

To mitigate this vulnerability, reactor-netty-http has been upgraded to 1.1.25.

9.4.0.0

45740

XE-14691

Documentation

Incorrect Description of Postgresql Properties

**Description**

Existing documentation has wrong description for property install.pg.db.name and install.pg.owner.

**Resolution**

Correct documentation for property install.pg.db.name as database name, and install.pg.owner as database schema name.

9.4.0.0

XE-14738

Aggregation  
REST

RestCycle UDR Results In An Error When Stored In The Aggregation Session UDR

**Description**

In {{DRDataInputStream}}, an error may occur if the list type is instantiated without a constructor.

**Resolution**

This is resolved by replacing {{Arrays.asList()}} with {{new ArrayList()}} to ensure the list is modifiable and avoid potential errors related to immutability.

9.4.0.0

45733

XE-14824

Documentation

Authorization Server Documentation Updated

**Description**

Information regarding enabling and configuration of the authorization server for Authorization Server are contained within two different pages, the Authorization Server Properties page and the Enabling Authorization Server page.

**Resolution**

The two pages are now linked and information populated across either pages are now easily found.

9.4.0.0

XE-14830

Core

Not Possible To Decrypt Configurations With Legacy Encryption

**Description**

Old encrypted configuration that were originally encrypted with the old encryption scheme of MediationZone 8.0 or earlier are not possible to decrypt and view

**Resolution**

It is now possible to decrypt such configuration in the desktop or by using the command line {{configuration}} command

9.4.0.0

XE-14836

Documentation  
Ultra

Error Messages for Ultra Definitions Unclear

**Description**

Built-in UDR types cannot be used in Ultra definitions files, and the error messages displayed when a user attempts to add them are not very clear.

**Resolution**

Two error messages have been rewritten to be clearer, and relevant documentation has been updated to elaborate on this.

9.4.0.0

XE-14843

Ultra

Unclear Error Messages in Ultra Definitions Files

**Description**

Built-in UDR types cannot be used in Ultra definitions files, and the error messages displayed when a user attempts to add them are not very clear.

**Resolution**

Two error messages have been rewritten to be clearer, and relevant documentation has been updated to elaborate on this.

9.4.0.0

45986

XE-14962

MZ Installation

PostgreSQL Grant Role Error in Log

**Description**

While executing the Postgres MZDB creation script (postgre\_create\_instance.sh), the script completes successfully. However, an error appears in the mz\_db.log “LINE 1: GRANT mzowner TO ${install.pg.admin};”.

**Resolution**

The issue has been resolved. The install.pg.admin property has now been added to the install.xml file.

9.4.0.0

45577

XE-15008

JSON Decoder

Json UDR Types Do Not Have Backwards Compatible Serializations

**Description**

If either of the two UDR types {{json.JsonObject}} or {{json.JsonArray}} are serialized in MZ8, they cannot be read after upgrading to MediationZone 9. This limitation may disrupt the reading of MZTagged data or old aggregation sessions containing UDRs of these types.

**Resolution**

This issue has been resolved by restoring the support for reading these UDR types in MediationZone 9, ensuring proper conversion of old MediationZone 8 data.

9.4.0.0

46012

XE-15009

Desktop Launcher

Desktop Launcher Jar Is Not Signed

**Description**

In contrast to all our other jars, the Desktop Launcher jar is not signed.

**Resolution**

The Desktop Launcher has been updated and is now signed.

9.4.0.0

44096

XE-15117

Devkit  
Documentation

Incorrect Descriptions of OSGi and Export Packages in Documentation

**Description**

The descriptions of the osgi and exportpackages options are incorrect in the DTK documentation.

**Resolution**

The documentation has now been updated.

9.4.0.0

45577

XE-15165

JSON Decoder

The JSON UDR Types May Be Mapped To Incorrect Class

**Description**

The JSON UDR types {{json.JsonObject}} and {{json.JsonArray}} may be mapped to the incorrect classes in validation or generation, causing workflows to become invalid or abort in runtime with {{ClassCastException}}. This was caused by the fix for XE-15008 introducing alternative incorrect mappings, making the actual class chosen indeterminate.

**Resolution**

The issue has been fixed so that those UDR types now are always mapped to the correct classes.

9.4.0.0

46018

XE-15195

Ultra

Terminators Sometimes Missing Or Duplicated In Encoder Output

**Description**

When you have a list field with a {{terminated\_by}} specification, this is encoded incorrectly for empty lists and the terminator is missing in the output. There are other situations where the specified terminator for a UDR type field can instead be duplicated in the output.

**Resolution**

Encoding of Ultra formats with {{terminated\_by}} specifications have been fixed. There is an optional property {{mz.ultra.terminator.backcomp}} that can be used to recreate the old behavior for backwards compatibility reasons.

9.4.0.0

46557, 47430

XE-15196

Diameter

Running Diameter Over SCTP not Possible

**Description**

Running Diameter over SCTP does not work anymore.

**Resolution**

This problem has now been fixed and you can run Diameter over SCTP.

9.4.0.0

46201

XE-15198

MZ Installation

Installation Readme Contains Outdated Links

**Description**

The installation readme.txt file contains links that direct users to the outdated installation guide.

**Resolution**

Update the installation readme.txt file with the correct links

9.4.0.0

XE-15215

Web Services

Vulnerability in velocity-engine-core

**Description**

A high-severity vulnerability (CVE-2024-47554) was identified in the velocity-engine-core library.

**Resolution**

We have upgraded velocity-engine-core from version 2.3 to 2.4 to address the vulnerability.

9.4.0.0

XE-15216

Apache Commons

Uncontrolled Resource Consumption Vulnerability

**Description**

The project has updated its dependency on Apache Commons IO from version 2.11.0 to 2.16.1. This update addresses a critical Uncontrolled Resource Consumption vulnerability (CVE-2024-47554) in Apache Commons IO. The vulnerability was found in the org.apache.commons.io.input.XmlStreamReader class, where maliciously crafted input could lead to excessive CPU consumption, causing potential performance degradation or denial of service. The affected versions of Apache Commons IO are from 2.0 to before 2.14.0.

**Resolution**

Upgrading to Apache Commons IO 2.16.1 resolves the vulnerability (CVE-2024-47554) by fixing the issue in the XmlStreamReader class. Users are now protected from the uncontrolled resource consumption problem, and the project benefits from additional security and performance improvements introduced in later versions of the library.

9.4.0.0

XE-15265

Avro

Security Vulnerability in Apache Avro and Apache Commons Compress Libraries

**Description**

There was a security vulnerability (CVE-2024-47561) in Apache Avro where schema parsing in the Java SDK of versions \*1.11.3\* and earlier allowed for the possibility of arbitrary code execution by malicious actors.

**Resolution**

This vulnerability has now been removed by upgrading Apache Avro from version 1.11.3 to 1.11.4 and Apache Commons Compress from version 1.25.0 to 1.26.1, which also brings the library up-to-date with the latest bug fixes and performance improvements, ensuring better stability.

9.4.0.0

46086

XE-15266

Events

Event Filter Table Does not Allow Custom Values

**Description**

In the Event Notification and Alarm Detection profiles, it was not possible to enter custom values in the Match Value dialogs, and the contents of the dialogs did not resize properly when the dialog was resized.

**Resolution**

The Edit Match Value dialog in the Event Notification profile and the Edit Alarm Condition dialog in the Alarm Detection profile have been enhanced to dynamically resize their contents when the dialog is resized. Additionally, the Edit Match Value dialogs in both profiles now support custom values.

9.4.0.0

46214

XE-15300

Conditional Trace

Conditional Trace Does Not Work for Responses from REST and SAPCC Agents

**Description**

Responses from the REST Client and SAP CC Clients are not included in the traces from Conditional Trace.

**Resolution**

Those agents now support Conditional Trace and both request and response will be included in any produced traces.

9.4.0.0

XE-15412

Ultra

Regenerateconfigs Does Not Regenerate Ultra Encoders

**Description**

The {{regenerationconfigs}} command does not regenerate Ultra encoder classes. This can cause bug fixes and generation related configuration not to take effect during upgrade or manual calls of {{regenerateconfigs}}.

**Resolution**

The issue has been fixed and Ultra regeneration is now handled correctly.

9.4.0.0

XE-15462

Workflow Packages

Some Workflow Packages May Be Incomplete

**Description**

When creating a workflow package containing an Ultra encoder, it is possible for the workflow package to be incomplete and be missing some generated Ultra classes. In such cases, if you import that package to a clean system and run it there, the encoder may fail with a {{ClassNotFoundException}}.

**Resolution**

The issue has been fixed so that workflow package creation will include all necessary Ultra classes.

9.4.0.0

45752

XE-15498

Pico

The PID File Being Removed Can Make Startup Fail

**Description**

If the pid file under MZ\_HOME/log directory is removed during the {{mzsh startup}} command, then the startup will be reported as failed by mzsh

**Resolution**

The startup handling no longer depends on this file being available while waiting for process startup to complete

9.4.0.0

45515

XE-15500

JSON Decoder

jsonDecodeUdr Does not Handle Invalid Date Strings Correctly

**Description**

The jsonDecodeUdr APL function does not handle invalid date strings correctly for optional date fields. Those optional fields are just set as absent, which should only be done if the field is the JSON null value.

**Resolution**

Now if the date value in JSON is not a valid date, it will get the actual value null, but it is still marked as present.

9.4.0.0

46384

XE-15572

MZSH

Problem Running MZSH Command when Platform Is not Running

**Description**

There was a error running a mzsh command with credentials when platform was not running.

**Resolution**

Now it is possible to run a command with credentials when platform is not running.

9.4.0.0

46392

XE-15573

Documentation  
HTTPD

Documentation Missing for Property

**Description**

Information is missing in the documentation for the property mz.httpd.security.redirect.

**Resolution**

This problem has now been fixed and documentation added.

9.4.0.0

XE-15601

Conditional Trace

HTTP2 Client Error Response Not Visible In Conditional Trace

**Description**

When you have a workflow using the HTTP2 Client agent configured with “Route Error UDR”, then any such error UDRs are not visible in Conditional Trace.

**Resolution**

The agent support for Conditional Trace has been fixed and all routed UDRs are visible in the trace.

9.4.0.0

46469

XE-15634

Aggregation  
Ultra

Batch-Based Real-Time Forwarding Agents Cause Excessive Logging When Aborting

**Description**

The “batch-based” realtime forwarding agents cause excessive logging when aborting. There will often be system log entries with messages “Data can't be consumed since agent is in exception state” and also “Agent has been stopped, no further input allowed.”

**Resolution**

Those log entries were uninformative and also redundant since they only happened during aborts and the original abort message is enough. Therefore these extra messages have been removed.

9.4.0.0

45859

XE-15644

Swing Desktop

Execution Manager Detail Views not Persistent for LDAP Users

**Description**

Opened detail views in the execution manager disappear after logging out and logging in again for LDAP-authenticated users.

**Resolution**

The issue is fixed, and LDAP-authenticated user preferences persist between login sessions.

9.4.0.0

46304

XE-15648

Documentation

Removed Workflow Profiler not Documented

**Description**

Information about the deprecated function ‘Workflow Profiler’ was missing in the MediationZone 9.x and UEPE Release notes. The function was removed after version 8.3.

**Resolution**

The function has been added to the ‘Deprecated and removed functionality appendix' document tables. These pages are linked in all Release notes for UEPE and MZ 9.x under the heading ‘Important Information’.

9.4.0.0

45752

XE-15674

Pico

Shutdown Command Returns Too Quickly Without PID File

**Description**

In a situation where the PID file has been removed from the log directory, the {{mzsh shutdown}} command is not dependable. It will return with success before the process has terminated.

**Resolution**

Shutdown now works without depending on the existence of this file.

9.4.0.0

45469

XE-15702

Documentation  
Logging

Missing Documentation For Log Forwarding

**Description**

The log forwarding documentation was not ported when the log forwarding feature was implemented.

**Resolution**

The documentation is now available and included in the user documentation.

9.4.0.0

46573

XE-15705

Documentation

Missing Description for System Command Flag

**Description**

The flag \[-l / --local\] was missing from the documentation describing the mzsh command ‘System'. The flag was specifically missing from the sections describing the subcommands, 'start', 'restart', and 'stop’.

**Resolution**

The flag has been added to the document titled ‘System' under the sections describing the 'start,’ 'restart,', and 'stop’ subcommands.

9.4.0.0

44096

XE-15753

Devkit

Package Version Not Validated

**Description**

When doing development toolkit development, the package version is not validated. This can cause problems for osgi packages where the version string must follow the standard.

**Resolution**

The version is now validated when osgi packages are created and when they are committed to the platform.

9.4.0.0

46301

XE-15794

HTTP/2

HTTP2 Client Agent Automatically Appends Cookies From Previous Responses

**Description**

HTTP2 Client agent automatically adds cookies from previous responses to new requests, and there was no way to disable this functionality. In some cases, this behaviour may not align with customer business requirements.

**Resolution**

A checkbox option has been added to the agent, allowing users to disable this behaviour if desired.

9.4.0.0

45097

XE-15802

Documentation

Upgrade Documentation Update For HTTPD Agent With Keystore Settings

**Description**

When the HTTPD agent contains keystore settings, this causes the workflow containing such agents to be deleted when an upgrade is performed.

**Resolution**

The documentation is updated to include the preparation steps for handling the HTTPD agent before the upgrade to prevent the workflow from being deleted when upgrading.

9.4.0.0

46626

XE-15808

Web Desktop

Possible NullPointerException In Desktop

**Description**

In the Configuration Browser, the shortcut key press of Ctrl + Enter results in NullPointerException when no configuration or folder is selected.

**Resolution**

Ignore the shortcut key press when Context Menu is not applicable.

9.4.0.0

46571

XE-15851

APL

Show Definition and Show Usages Greyed Out

**Description**

The Show Definition and Show Usages are sometimes greyed out in the context menu when they should not be.

**Resolution**

The context menu items are now enabled when they should be.

9.4.0.0

46642

XE-15882

Events  
Workflow Packages

Events not Detected after Export as Workflow Package

**Description**

When exporting an Event Notification using a customer event type as a Workflow Package, it cannot detect the events in the system. You will get errors when opening the Event Notification.

**Resolution**

This problem has now been fixed and the events should be found in the system after an export as a Workflow Package.

9.4.0.0

46643

XE-15920

Realtime Batch

BatchRT Disk Forwarding Volume UDRs closing criteria not working

**Description**

If the Disk agent detects the input type as bytearrray, it does not bother to count the number of UDRs consumed and also no checking for file closing criteria in terms of UDR count. Therefore the Volumes (UDRs) criterion configured on the Disk agent will never be met.

**Resolution**

Modified the algorithm so that it supports both the byte count and UDR count while checking for file closing criteria.

9.4.0.0

XE-15928

Devkit

pcreate Cannot be Used with the -osgi Argument

**Description**

When running the pcreate command for DevKit packages with the -osgi argument set to true, it fails.

**Resolution**

This problem has now been fixed and the pcreate command can be used with the -osgi argument. The documentation and help text for the -osgi, -exportpackages, and -exported arguments have also been updated to clarify this a bit.

9.4.0.0

46650

XE-15942

Configuration Browser

Right-click Option Applies to the Wrong Element

**Description**

When right-clicking on a different element than the element with a selected check box, the action selected will be applied to the element with the check box selected and not the right-clicked element.

**Resolution**

This problem has now been fixed and the action selected will be applied to the right-clicked element.

9.4.0.0

46649

XE-15943

Vaadin

Element in Focus not Higlighted

**Description**

When navigating the interface using the keyboard, the element with current focus is not highlighted, which make keyboard navigation hard.

**Resolution**

This problem has now been fixed and a border will indicate the selected element in focus.

9.4.0.0

46634

XE-15944

Compression/Decompression

Decompressor Agent may Cause Thread Leaks

**Description**

Workflows using the Compressor or Decompressor agents may leak threads. The internal compression worker threads are correctly cleaned up in all cases.

**Resolution**

All threads are now stopped when the workflow is stopped, and there will never be more than one running worker thread per running workflow and agent.

9.4.0.0

46715

XE-15980

Vaadin  
Web Desktop

Inconsistent Behavior when Accessing Non-Existing Endpoints

**Description**

When using the URL to navigate to a non-existing desktop endpoint, you are redirected to the main page, while doing the same for a non-existing configuration endpoint, an empty New Configuration page is displayed, which is inconsistent.

**Resolution**

This problem has now been fixed, and the behaviour is consistent. You will be redirected to the main page.

9.4.0.0

46705

XE-16042

Git Support

Git-backed System Export creates merge commits as different user

**Description**

If newer commits are in the remote repo, System Exporter will perform a git pull while exporting the configuration. System Exporter uses the author information from the git config while merging the commits instead of the MediationZone user who conducts the system export.

**Resolution**

The author information has been updated to use the MediationZone user who conducts the system export.

9.4.0.0

46750

XE-16043

Pico Management/Viewer

Picos Marked For Shutdown Not Shown as Such

**Description**

When using the mzsh command pico -mark\_for\_shutdown, the affected pico was not displayed as "Marked For Shutdown" in the Pico Viewer in the Legacy Desktop.

**Resolution**

The Pico Viewer in the Legacy Desktop has been updated to correctly display the "Marked For Shutdown" state. Additionally, both the Pico Viewer and Pico Management in the Desktop have been updated to show the "Marked For Shutdown" state in the table.

9.4.0.0

46753

XE-16046

MZSH

Updated Exit Code for MZSH Command

**Description**

When running mzsh pico -mark\_for\_shutdown with incorrect argument, exit code 5, unexpected error is returned even though this is not unexpected.

**Resolution**

This problem has now been fixed and exit code 1 is returned for incorrect argument.

9.4.0.0

46782

XE-16052

Documentation  
Oracle Database

Incorrect Documentation for Setting Up Oracle RAC

**Description**

The steps for setting up an Oracle RAC connection in the documentation are incorrect.

**Resolution**

The documentation has now been updated to describe the correct steps.

9.4.0.0

46746

XE-16053

Conditional Trace

Conditional Trace Only Started Traces From Collector Agents

**Description**

Conditional Trace could not create new traces except for collector agents. That means that if some UDR matching the filter is created in some other type of agents, this will not be caught in the trace.

**Resolution**

The filter rules will now be checked against all routed data in the workflow

9.4.0.0

XE-16060

Pico Management/Viewer

Empty Containers Are Not Available In UI

**Description**

If you have a container which contains no picos, then this is not visible in the Pico Management.

**Resolution**

The issue has been fixed and you can now for example add a new pico to the empty container in Pico Management.

9.4.0.0

46795

XE-16066

Data Veracity

Large Data Sets in Data Veracity Using PostgreSQL Causes EC to Shutdown

**Description**

Large data collection in Data Veracity causes execution context to shutdown with PostgreSQL.

**Resolution**

Configured a fetch size to the statement to retrieve data by batches for PostgreSQL.

9.4.0.0

XE-16080

Compression/Decompression

Decompressor Agent Aborts When No Batch Is Processed

**Description**

In a scenario where a batch workflow with a Decompressor agent has no input data, the agent may abort with a NullPointerException.

**Resolution**

The issue has been fixed.

9.4.0.0

XE-16116

Kafka

Vulnerability in Apache Kafka

**Description**

A vulnerability, CVE 2024-31141 was detected in the Apache Kafka version used.

**Resolution**

Apache Kafka has now been upgraded to 3.8.0 to removed this vulnerability.

9.4.0.0

48343

XE-16161

Upgrade

Execution Container Does not Execute topo setupremote During Installation or Upgrade

**Description**

During the installation or upgrade of an execution container, the topo setupremote command is not executed automatically.

**Resolution**

The property install.str.remote.enabled has been ported to the MZ9 install.xml file.

9.4.0.0

46746

XE-16327

Conditional Trace

Conditional Trace Can Not Filter On UDR Sub Types

**Description**

The Conditional Trace UDR field filtering logic can not filter on all fields. For example if a UDR field has a value that is of a sub type of the declared field value, then fields in the sub type are not accessible in the configuration.

**Resolution**

A new sub field configuration field has been introduced to allow for filtering on any composite field name.

9.4.0.0

46884

XE-16330

Liquibase

Install/Upgrade Fails Due to Permission Issues

**Description**

Fail to install/upgrade if JDBC user does not have access to create Public Synonyms when using Oracle as System DB.

**Resolution**

No Public Synonyms are created during installation/upgrade.

9.4.0.0

XE-16331

Documentation

Webserver Properties Undocumented

**Description**

There are two properties that can be used to configure the webserver for Desktop that are not documented; ui.webserver.port and ui.webserver.host.

**Resolution**

These properties have now been documented

9.4.0.0

46777

XE-16350

Pico

EC Group Members Not Added Automatically During System Import

**Description**

During System Import using an MZ8 export of EC Group, the {{pico.group}} property of member ECs was not updated.

**Resolution**

The System Import has been updated to ensure that the {{pico.group}} property of member ECs is correctly updated when using an MZ8 export of the EC Group.

9.4.0.0

46893

XE-16372

Core

System Log Incorrectly Reports License Violation Error

**Description**

The license entry “Distributed Storage” is not included in the feature and so is not detected as licensed by the license server, even though it is enabled in the system as a dependent package. This can cause incorrect license violation messages in the system log.

**Resolution**

The feature mapping has been corrected so that the system is correctly identifying this package as licensed.

9.4.0.0

XE-16374

Workflow Packages

Ordered Routing Does not Work in Workflow Packages

**Description**

When a workflow with the workflow strategy Ordered Routing selected is exported as a workflow package, the workflow aborts when run in the package.

**Resolution**

This problem has now been fixed and workflows with Ordered Routing selected will run as expected in a workflow package.

9.4.0.0

46963

XE-16486

Pico

Unreachable ECs Block Startup Even When Known Not Running

**Description**

In some error scenarios where an EC process has unexpectedly died, the EC may end up as Unreachable and block restart of the process

**Resolution**

Now the mzsh “shutdown”, “kill”, and “startup” commands should try to synchronize state with the platform if it is locally known.

9.4.0.0

46965

XE-16503

Swing Desktop  
Workflow Group

Renamed Workflows not Updated in Workflow Groups

**Description**

Renamed invalid workflow not updated when running the wfgrouplist command.

**Resolution**

Fixes so that invalid workflow will correctly update the configuration to the system.

9.4.0.0

46990

XE-16533

External References  
Parquet

External Reference not Working for Parquet

**Description**

Validating a Parquet profile with a schema configured in an External Reference configuration results in a null error.

**Resolution**

The support for External Reference has been fixed for Parquet Profile.

9.4.0.0

46998

XE-16567

Workflow Bridge

Workflow Bridge Causes Workflow to Remain in Running State

**Description**

In some cases, if a cancel batch command is followed by an abort, the workflow may continue running and needs to be stopped using immediate mode.

**Resolution**

The issue was caused by incorrect handling of threads during the stop process. The thread handling has now been fixed, enabling the workflow to correctly shutdown.

9.4.0.0

47064

XE-16584

Configuration Browser

Looping Error in Desktop

**Description**

When closing multiple unsaved tabs at once, the Desktop client throws a StackOverflowError in an endless loop.

**Resolution**

A fix has been implemented, and unsaved tabs on the Desktop client can now be closed in bulk without error.

9.4.0.0

46903

XE-16594

External References

External Reference Field Incorrectly Editable

**Description**

The Value Type field in External Reference is editable when user don´t have access right to save the profile.

**Resolution**

Value Type field is now not editable when user don´t have permission to change it.

9.4.0.0

46996

XE-16606

Web Desktop

Pico Management Ignores Custom Template Prefix When Creating Pico

**Description**

When creating a new pico in Pico Management using a custom template, the custom template prefix was not applied to the resulting pico configuration. Instead, the default template prefix was used, causing a template mismatch.

**Resolution**

Pico Management has been updated to correctly apply the custom template prefix when creating a new pico.

9.4.0.0

47081, 47073

XE-16611

Oracle Database

Maximum Number of Open Cursors Reached Using Oracle

**Description**

ORA-01000 observed in platform installed with Oracle system database. This issue was partially fixed on 9.3.1.0, the impacted area was more than what was initially seen from the java stacktrace.

**Resolution**

We apply the fixes to all database classes and all issues, ORA-01000 no longer occurs.

9.4.0.0

47061

XE-16630

SQL

SQL Collection Fails to Select from Large Tables

**Description**

Workflow aborted with out of memory exception whenever SQL Collection agent select from a super large database table no matter what result set size is configured. The result set size property seems like not taking effect at all as the SQL Collection agent appears to be trying to load the whole table all at once.

**Resolution**

Set the number of rows to fetch from the database based on the result set size prior to prepare statement execution.

9.4.0.0

47144

XE-16666

Documentation

Missing Documentation for JSON Format Function

**Description**

The JSON Format function was missing from the MZ 9.x documentation.

**Resolution**

The JSON Format function has been updated in the 'JSON Encoding Functions' section for all MZ 9.x doc versions.

9.4.0.0

47136

XE-16668

MZ Installation

PostgreSQL Script Cannot Be Used Non-Interactively

**Description**

Executing PostgreSQL initialization script will prompt user for admin password which prevents user from using automation tools.

**Resolution**

Added admin password property in install.xml to allow the script to be executed without the prompt.

9.4.0.0

47066

XE-16682

Web API

System Task Workflows Not Available Through Operations API

**Description**

While retrieving workflow status information, the workflows under “System Task” are excluded.

**Resolution**

Modified the filtering so that it retrieves the workflows under “System Task”.

9.4.0.0

SF47132

XE-16709

Encoder

Terminator Character Removed From Field Value In Ultra Encoding

**Description**

When encoding for example a simple string field with a value which ends in the same character as is used as terminator, then this character is removed from the output. This can break encodings for some CSV formats. This is a change that was introduced in the fix for \[https://digitalroute.atlassian.net/browse/XE-15195|https://digitalroute.atlassian.net/browse/XE-15195|smart-link\].

**Resolution**

Now, the character is not removed from the value for simple fields (as opposed to list or record type fields). The output is the same as in earlier product versions.

9.4.0.0

45805

XE-16710

Documentation  
PCC

Read Operation not Mentioned in Documentation for PCC Errors

**Description**

In the documentation for pccLastERrorCode and pccLastErrorMessage, the read operation is not mentioned among the operations you can retrieve error codes for.

**Resolution**

The documentation has now been updated to mention the read operation as well.

9.4.0.0

47037

XE-16711

Pico Management/Viewer

Incorrect Error Status for mzsh pico -view

**Description**

The mzsh pico -view command will display an error status if a critical error occurs in Pico. By default, the critical error log is located in the $MZ\_HOME directory as {pico\_name}\_criticalerror.log.

**Resolution**

Even after the issue causing the critical error is resolved, the error will persist in the pico -view output until the critical error log file is renamed or removed. Navigate to the $MZ\_HOME directory and rename or remove the {pico\_name}\_criticalerror.log file. Once this is addressed, the error status in the pico -view command will disappear.

9.4.0.0

XE-16724

SSO

Unclear Error Message at Login

**Description**

When trying to login to Desktop with a user not associated with an access group, the error message does not tell you what the problem is.

**Resolution**

The error message has now been updated to tell the user why login is not possible.

9.4.0.0

46997

XE-16726

Analysis

CancelBatch Throws Exception when Using Thread Buffer

**Description**

When executing batch workflows with thread buffer enabled, an exception is thrown when cancelBatch is called.

**Resolution**

This problem has now been fixed and an exception will not be thrown when cancelBatch is called.

9.4.0.0

47325

XE-16851

Web Desktop

Shortcut Keys Do not Work

**Description**

When using the Ctrl+Enter shortcut key combination to open a popup menu, nothing happens regardless if something is in focus or not.

**Resolution**

This problem has been fixed and the popup menu opens as expected when using the shortcut keys.

9.4.0.0

47094

XE-16857

ECS

Missing DB Indexes ImpactS ECS Performance

**Description**

There were 3 indexes missing in MZ 9 ECS tables.

**Resolution**

Re-create the missing indexes.

9.4.0.0

47241

XE-16876

MZ Installation

Archive Cleaner too Slow

**Description**

An index on the archive\_mims table is missing in MediationZone 9.x.

**Resolution**

Added the index to improve SQL performance.

9.4.0.0

47421

XE-16900

Shared Table Profile

Column Handling for Oracle NUMERIC Differes Between Versions

**Description**

Oracle NUMERIC column handling when using the Shared DB profile in MZ 9.3 differs from previous versions. The method of creating the table cell has been revised.

**Resolution**

A new property has been created: \*‘mz.inmemory\_table.bigdecimal.creation.revised’\*. It gives you the option to choose between the new and old methods for creating the table cell.

9.4.0.0

XE-16908

SAP RFC Profile

Inconsistent Warning Messages when Stopping Workflows

**Description**

When clicking ‘stop’ on a running workflow containing multiple SAP RFC Processor agents, the following warning message appears intermittently in the System Log. “Workflow has triggered stop without a stop signal from the user, a potential error could have occurred." This message is only meant for aborted workflows and should not appear when the workflow is manually stopped.

**Resolution**

The logic for determining when to dispatch warning messages has been corrected, ensuring the message is not shown when the workflow is manually stopped.

9.4.0.0

XE-16922

System Import/Export

Systemimport Does Not Update Access Group Permissions

**Description**

When importing a configuration using System Import, permissions were not updated even if the Preserve Permissions option was unchecked (in Desktop) or the \_-pp | -preservepermissions\_ parameter was not used.

**Resolution**

This issue has been fixed. Now, importing a configuration updates its permissions unless the Preserve Permissions option is selected or the \_-pp | -preservepermissions\_ parameter is used.

9.4.0.0

XE-16924

Upgrade

Pico Groups Defined In STR In MZ8 Are Not Migrated

**Description**

If in MZ8, an EC was connected to a pico group using the {{settings}} section of the STR configuration, then the association between that EC and the group will be lost when upgrading to MZ9.

**Resolution**

This situation is now correctly handled, and the EC will still be assigned to the group after the upgrade.

9.4.0.0

47065

XE-16952

REST API

Operations REST Interface Displays Null

**Description**

Operations REST Interface displaying null values when certain install.xml properties relating to host address are empty.

**Resolution**

Retrieve the appropriate host address in order to display the correct values.

9.4.0.0

XE-16958

Snowflake

Vulnerability in Snowflake

**Description**

A vulnerability has been identified in the current version of Snowflake being used.

**Resolution**

To mitigate this vulnerability, Snowflake has been upgraded to 3.22.

9.4.0.0

47472, 48193

XE-16962

Amazon Redshift

Potential SQL Injection Risk Using DB Profile with Redshift

**Description**

A SQL injection–like issue may occur when using a DB Profile with an Amazon Redshift database in simple query mode (where parameter values are directly inlined into the SQL query). Under specific conditions, this could lead to unintended SQL execution.

**Resolution**

This vulnerability has been mitigated by updating the Redshift JDBC driver to a patched version.

9.4.0.0

47585

XE-16979

SAP RFC Profile

Scrollbar Missing in SAP RFC Profile

**Description**

In Legacy Desktop, the scrollbar does not appear when SAP RFC profile opened in smaller display size. This causes some of the content invisible to the user.

**Resolution**

The scrollbar has now been added to SAP RFC profile whenever it is opened in smaller display size in Legacy desktop.

9.4.0.0

47614

XE-17036

Documentation  
Topo

Topo reset --from Flag Does not Handle Invalid Source Registry

**Description**

Topo reset command "--from" parameter doesn't handle invalid source registry.

**Resolution**

The command is now updated to print more explanatory messages.

9.4.0.0

47611

XE-17058

Topo

The topo reset Command Removes Registry

**Description**

The “topo reset” command removes the .active registry when there is an issue with the atomic move.

**Resolution**

The command has now been amended to avoid the removal of .active directory.

9.4.0.0

XE-17067

MZSH  
Topo

Commands Missing in mzsh help Command Output

**Description**

The mzsh \_topo\_ and \_system\_ commands are missing from the list when running the \_help\_ command.

**Resolution**

The mzsh \_topo\_ and \_system\_ commands have been included in the output of \_help\_ to ensure that they can be found and used correctly.

9.4.0.0

47229

XE-17108

Data Veracity

Error may Occur when Searching for Data Veracity Error Codes

**Description**

Searching in Data Veracity Error codes may hit error if the error codes is import from MZ8.

**Resolution**

Handling the error and prevent throwing java error stack trace to user.

9.4.0.0

XE-17117

Vaadin

Agent's Properties Not Visible In Workflow Properties

**Description**

When a new agent is added to the Workflow Editor in Desktop, its properties are not visible in Workflow Properties until the agent configuration has been opened and saved.

**Resolution**

The agent’s properties are now visible in Workflow Properties immediately after adding it to a workflow, without the need to configure the agent.

9.4.0.0

XE-17129

Netty

Vulnerability in Netty Library

**Description**

The CVE, CVE-2025-24970, has been detected in Netty Library from version 4.1.91.Final through to 4.1.117.Final.

**Resolution**

The Netty library used by MZ has been updated to 4.1.118.Final where the CVE has been fixed.

9.4.0.0

47627

XE-17166

Access Control

White Spaces Allowed in Passwords

**Description**

There are missing white spaces validation on web desktop and mzsh change-password.

**Resolution**

White space validation is now added.

9.4.0.0

48070

XE-17168

Access Control

System Log Logging Group Assignments

**Description**

System log does not log group assignments to SSO and non-SSO users.

**Resolution**

Add the additional system logging during any groups changes for SSO and non-SSO users.

9.4.0.0

47635

XE-17174

SAP CC

Workflows Using SAP CC with TLS Get Stuck

**Description**

This issue might occur when running workflows using the SAP CC Online agent or the SAP CC Batch agents. In cases where the SAP CC API execution is blocked while attempting to establish a TLS connection with an SAP CC Server, the workflow using the SAP CC agent will wait indefinitely, remaining stuck in the Loading status. Additionally, the stuck workflow will not respond to stop attempts (e.g., clicking Stop in the Workflow Monitor). Subsequent workflows using the same SAP CC agent on the same Execution Context will also become stuck in the Loading status. To work around this issue, you can either restart the Execution Context or execute the workflow using the same SAP CC agent on a different Execution Context.

**Resolution**

This fix ensures the blocked workflow is aborted after the timeout duration specified in the SAP CC agent settings. Once aborted, the workflow can be retried without restarting the Execution Context or switching to a different Execution Context.

9.4.0.0

XE-17179

Core

Vulnerabiltiy in json-smart Library

**Description**

The current version of json-smart (2.5.0) has a vulnerability that can allow attackers to trigger DoS with malicious input. This vulnerability can easily be exploited over a network without privileges and low complexity.

**Resolution**

The json-smart library is upgraded to 2.5.2 which does not have this vulnerability.

9.4.0.0

XE-17198

Workflow Bridge

Workflow Bridge Fails when Using Synchronous Routing

**Description**

When using synchronous route on workflow bridge collector while the workflow with the workflow bridge forwarder is also in the same execution context, decoding failed on the collector end.

**Resolution**

Workflow bridge collector runs on the correct thread that resolves this issue.

9.4.0.0

47477

XE-17209

UI Builder

UI Builder Agent has Hardcoded Links

**Description**

UI Builder Icon component previously needed internet access to download icons.

**Resolution**

An alternative library is now bundled with the product, which works when no internet access is available.

9.4.0.0

47789

XE-17251

Web Desktop

No Available Downloads Causes Exception

**Description**

When there are no resources to download you will get an error message when clicking on the Download option in Desktop.

**Resolution**

This problem has now been fixed, and you will not get an error message.

9.4.0.0

XE-17280

Core

Excessive Usage of PermGen Space

**Description**

In some cases, references to old classloaders are kept too long, leading to excessive usage of PermGen space, since the garbage collector can not remove unused classes. This affects both platform and Execution Context processes.

**Resolution**

The issue has been fixed and PermGen space usage has been reduced

9.4.0.0

45740

XE-17282

Documentation  
Postgres Database

Incorrect Documentation for Schema Ownership

**Description**

The documentation does not include that a schema with the same name as {{mz.jdbc.user}} is created and owned by {{mz.jdbc.user}}, similar to the {{install.pg.owner}} schema.

**Resolution**

The documentation now indicates that a schema named after {{mz.jdbc.user}} is created and owned by {{mz.jdbc.user}}.

9.4.0.0

48111

XE-17409

Pico Management/Viewer

Pico Management Requires Administrator Access

**Description**

The Pico Management requires Administrator rights to start, stop, or edit.

**Resolution**

It is now enough to have the Pico Management Write Access rights.

9.4.0.0

47959

XE-17470

SAP RFC Profile

SAP RFC Profile Invalid Caching After Connection Failure

**Description**

When the agent aborts due a connection failure due to invalid login credentials, the configuration information that was cached is not cleaned up properly. Even after correcting the login credentials, the invalid cache will prevent a successful connection.

**Resolution**

Add error handling in the connection failure scenario to perform clean up on the cache to remove the incorrect login credentials.

9.4.0.0

XE-17472

Workflow UI

Improved Color Contrast in Workflow Editor

**Description**

In Workflow Editor, agent and route names appeared small and were difficult to read, impacting user readability and overall experience.

**Resolution**

Enhanced visual clarity has been implemented by adjusting color contrast, opacity, and font weight for both light and dark modes. In light mode, to differentiate between agent and route names, agent names are now displayed with a border, while route names remain without.

9.4.0.0

XE-17519

Configuration Browser

Subfolders Causes ClassCastException on Configuration Update

**Description**

If you have subfolders enabled, any configuration update can cause exceptions in Configuration Browser.

**Resolution**

This problem has now been fixed, and the Configuration Browser handles updates correctly even with subfolders enabled.

9.4.0.0

XE-17528

Documentation Generator

Configurations With Large Documentation Can Not Be Saved Or Imported

**Description**

There is a fairly small size limit on the documentation that can be added to a configuration. If the documentation is too large, then the configuration will fail to save. This also impacts system import and upgrade from MediationZone 8.3 or earlier.

**Resolution**

The database schema has been changed and the documentation is now saved in a CLOB field.

9.4.0.0

XE-17543

SSO

Removing State Parameter Prevents SSO Login

**Description**

Login with SSO throw an exception if the URL parameter \_state\_ was removed by the Identity Provider.

**Resolution**

This is now corrected, and it is accepted that the Identity Provider removes the \_state\_ parameter if it is empty.

9.4.0.0

XE-17547

Configuration Browser

Improved Folder Selection in Configuration View

**Description**

Previously, the only way to select all configurations within a folder in the Configuration view was by using keyboard navigation (arrow down to the folder and press space). This method was not intuitive, and there was no way to achieve the same result by clicking.

**Resolution**

It is now possible to select all configurations within a folder by clicking on the folder in the Configuration view. All subfolders are automatically included in the selection.

9.4.0.0

XE-17600

MZ Installation  
SAP HANA

Platform Fails to Start During Installation Using SAP HANA with TLS

**Description**

During the installation of MZ with SAP HANA database using one-way TLS, the platform failed to start and throw the following error: “SAP DBTech JDBC: Cannot create key store of type . not found”.

**Resolution**

This issue has been resolved. The installation process now successfully completes with SAP HANA TLS enabled.

9.4.0.0

XE-17601

Kafka

The Kafka Collector Sets The Key Field Incorrectly

**Description**

The new Kafka collector sets the {{key}} value in the {{KafkaRecord}} UDR to the value instead of the key.

**Resolution**

The {{KafkaRecord}} fields are not populated correctly.

9.4.0.0

XE-17727

Vaadin

Error in Filename Template tab

**Description**

An error occurred when clicking a row in the MIM table on the \_Filename Template\_ tab in agents such as Disk and SFTP.

**Resolution**

This issue has been fixed. Clicking a row in the MIM table on the \_Filename Template\_ tab no longer causes an error.

9.4.0.0

XE-17798

Execution Manager

Expand/Collapse All Buttons Missing in Detail View

**Description**

The Workflow Groups shown in the Detail Views tab in the Execution Manager are collapsed by default, and there are no options to ‘Expand All’ or ‘Collapse All’.

**Resolution**

‘Expand All’ and ‘Collapse All’ buttons have been added to the Detail View tab in the Execution Manager.

9.4.0.0

XE-17799

System Log

Missing Workflow Column In Desktop System Log View

**Description**

The System Log view on the desktop is missing the Workflow column that displays which workflow the error originated from. The column is visible on the legacy desktop.

**Resolution**

The Workflow column is now visible in the System Log view on the desktop.

9.4.0.0

XE-17808

Audit

Validation Error on Audit in Workflow Properties

**Description**

The validation of workflows involving multiple audit tables was found to be invalid.

**Resolution**

Removed the invalid validation that cater for one table.

9.4.0.0

XE-17815

Audit

Changes to Audit in Workflow Properties not Updated

**Description**

Changes in Workflow Properties Audit tab is not reflected on web desktop, but on legacy desktop.

**Resolution**

Fix the display issue on Workflow Properties Audit tab, it is now showing latest changes.

9.4.0.0

XE-17847

ECS

Option Today is Missing in Period List

**Description**

Period list is not having Today as one of the option

**Resolution**

Added back "today" to period list

9.4.0.0

XE-17954

Configuration Browser

Option New Folder Missing in Menu

**Description**

The New Folder option was missing from the right-click menu when subfolders were enabled. Right-clicking a folder should show the New Folder option in this case.

**Resolution**

The New Folder option has been restored to the right-click menu. It now appears correctly when subfolders are enabled.

9.4.0.0

XE-18010

GTP' LGU+

NPE when Editing GTP LGU Agents

**Description**

A null pointer exception occurs when adding GTP agents to a workflow and trying to edit them.

**Resolution**

The agent can now be updated as required without any exceptions.

9.4.0.0

XE-18021

Workflow UI

Loss Of User Input In Invalid Agent Configuration

**Description**

When exiting the agent configuration dialog with partial or incomplete fields, no user input will be saved for the configuration when you reopen the agent’s configuration dialog.

**Resolution**

Any changes done on the agent configuration dialog will now be saved as is when exiting the dialog.

9.4.0.0

XE-18268

Kafka

Incorrect license check in Kafka agents

**Description**

An incorrect license check in the new Kafka agents caused error messages in the logs.

**Resolution**

This issue has been resolved. The Kafka agents no longer generate these error messages, as license validation is now correctly handled by the CodeServer.

9.4.0.1

XE-18326

Kafka

Kafka agent may abort after upgrade

**Description**

After upgrading the system, running a workflow containing a Kafka Batch Collector agent could result in a {{ClassNotFoundException}}, causing the workflow to abort.

**Resolution**

The code has been updated to correctly handle configurations created in older versions of the product, preventing the exception and allowing the workflow to run as expected.

9.4.0.2

49212

XE-19077

SAP CC  
Workflow Engine

The real-time workflow contains an SAP CC Notification agent that cannot be stopped

**Description**

When you try to stop the workflow containing an SAP CC Notification agent, the workflow would continue running.

**Resolution**

The issue is fixed where the workflow now stops.

9.4.1.0

XE-7338

APL

JSON Date Format Not Compliant with RFC 3339

**Description**

When using json APL functions, the date format used is not following RFC 3339, making it impossible to get a date format object which is compliant with RFC 3339.

**Resolution**

The property mz.json.date.format has now been added which can be used to control the date format for the json functions.

9.4.1.0

XE-11084

KPI Management

CVE-2023-44487 detected in spark library

**Description**

CVE-2023-44487 detected in spark library.

**Resolution**

The spark library is now upgraded to a version where that CVE is resolved.

9.4.1.0

46713

XE-13623

Workflow Table

The “Show Specific References” functionality for workflow instance is not available in the Web UI desktop.

**Description**

The “Show Specific References” functionality for workflow instance is not available in the Web UI desktop.

**Resolution**

Added the “Show Specific References” functionality for workflow instances in Web UI desktop.

9.4.1.0

XE-15199

Workflow Bridge

Exception occurs when using Aeron transport in Workflow Bridge

**Description**

When using Aeron as the transport protocol in Workflow Bridge, a Java exception may occur if you are running the system on Java 17.

**Resolution**

The issue with Java 17 has been fixed. We have updated the documentation to provide more information on how to configure the Aeron transport protocol in the workflow bridge.

9.4.1.0

46651

XE-15852

Workflow Table

Agent fields do not appear in workflow table if agent is not configured.

**Description**

Agent fields do not appear in workflow table if agent is not configured.

**Resolution**

Fix the issue to allow the fields to be added into the workflow table.

9.4.1.0

46845

XE-16487

Documentation  
SAP CC

Unclear SAP CC CCExceptionUDR Error Message and Undocumented BadUDRFormatException Error Type

**Description**

\*Description:\* SAP CC request UDRs, which represent charging requests, are validated before being sent to the SAP Convergent Charging server through workflows using SAP CC Online or Batch agents. If the validation of request UDR fields fails, a {{CCExceptionUDR}} with the {{BadUDRFormatException}} type is returned. Previously, the {{CCExceptionUDR}} error messages identified the problematic field but did not indicate which UDR had failed validation. This made it difficult to troubleshoot issues, especially when the request UDR contained multiple child UDRs. For example, an error message encountered during validation of a child {{PropertyUDR}} might simply state: "The Value is missing or empty", without identifying the specific UDR. Additionally, the {{BadUDRFormatException}} type was not documented under {{CCExceptionUDR}}, which further complicated error interpretation and resolution. \*Resolution:\* The error messages returned by {{CCExceptionUDR}} have been improved to include the name of the problematic UDR, making it easier to identify the source of the validation issue. For example, the same validation error for a child {{PropertyUDR}} now appears as: "sapcc.PropertyUDR - The Value is missing or empty". Furthermore, the SAP CC {{CCExceptionUDR}} documentation has been updated to include the {{BadUDRFormatException}} type, providing clearer guidance when debugging issues.

**Resolution**

9.4.1.0

46864

XE-16495

Reference Data Management

In Reference Data Management, the Abort Button does not function when exporting records.

**Description**

Reference Data Management Abort button does not stop the exporting records.

**Resolution**

The Abort button now stops the export.

9.4.1.0

44667

XE-16569

SFTP

Workflow using TMO Collection Strategy configuration exported from MediationZone 8 becomes invalid when imported into MediationZone 9.

**Description**

Workflow using TMO Collection Strategy configuration exported from MediationZone 8 becomes invalid when imported into MediationZone 9.

**Resolution**

Updated the validation logic in MediationZone 9.

9.4.1.0

47211

XE-16831

Database Profile

Connection Properties Ignored in DB Profiles with External References

**Description**

Connection properties are not retrieved properly if an External Reference is configured on the Database Profile. In this situation, the connection properties will be lost and will not be sent to the database server.

**Resolution**

Fixed the code in retrieving connection properties from the Database Profile when an External Reference is configured.

9.4.1.0

47351

XE-16889

Workflow Table

Field Mode Level of Workflow Dynamic Fields is "Final" Instead of "Default" Upon Creation

**Description**

In older versions, Workflow Dynamic Fields mode level was "Default" upon creation but for recent versions, the mode level is "Final" instead. However, the mode level "Default" is preferable upon creation because having the Dynamic Fields set to mode level other than "Final" is the typical usage. The additional steps needed makes it less efficient to create multiple workflows with multiple Dynamic Fields each.

**Resolution**

After the fix, the Workflow Dynamic Fields mode level upon creation is now "Default" instead of "Final".

9.4.1.0

47352

XE-16911

Swing Desktop  
Web Desktop  
Workflow Table

New or modified dynamics fields are not updated in the Workflow Table tab

**Description**

New or modified dynamics fields are not updated in the Workflow Table tab until the “OK” button of the Workflow Properties frame is pressed.

**Resolution**

Once the “OK” button on the Dynamics Fields tab is pressed, the dynamics fields will be updated and stored.

9.4.1.0

47340 47821

XE-16936

Swing Desktop  
Workflow Editor

Workflow Template Save Prompt Triggered When No Visible Changes to User Interface

**Description**

h3. Description Several issues were identified that could cause the system to prompt users to save a Workflow Template, even when no visible changes were made to the user interface: \* \*Oversensitive Route Change Detection:\* In some cases, double-clicking an agent could trigger a false-positive route change, prompting a save dialog. \* \*Incorrect Internal State:\* The system’s internal state for tracking route changes was sometimes inaccurate. This occurred if the state was not properly reset when entering or exiting Workflow Template Edit mode, or if unrelated agent configuration updates incorrectly modified the state. \* \*Internal Configuration Data Format Updates:\* Changes to the internal format of configuration data—resulting from bug fixes or feature enhancements—may also trigger a save prompt. This ensures that your saved configuration matches the latest required format. h3. Resolution \* The issues related to oversensitive route change detection and incorrect internal state management have been resolved. Users should no longer receive unnecessary save prompts due to these causes. \* Workflow Template save prompts will still occur when configuration data is updated to a new internal format. This behavior is consistent with previous MediationZone versions and ensures compatibility with system upgrades. However, these prompts are relatively rare when a configuration was created in an older system just only a few versions apart. \* \*Note:\* You may encounter more frequent save prompts when importing configurations from MediationZone version 8.3 to version 9.0 or newer, due to significant architectural changes between these versions.

**Resolution**

9.4.1.0

XE-17033

Black Box  
Workflow Editor

Unable to open workflow when agents are missing from the system

**Description**

If agents were missing from the system or lacked a valid license, opening a workflow would result in it hanging indefinitely.

**Resolution**

This issue has been resolved. Workflows containing missing or unlicensed agents can now be opened. An appropriate error message will be displayed in the UI, and the error will also be logged in the UI log file.

9.4.1.0

47614

XE-17036

Documentation  
Topo

Topo reset --from Flag Does not Handle Invalid Source Registry

**Description**

Topo reset command "--from" parameter doesn't handle invalid source registry.

**Resolution**

The command is now updated to print more explanatory messages.

9.4.1.0

47629, 48487

XE-17072

Documentation  
SSO

Proxy support enabled for SSO in SAP RISE

**Description**

In SAP RISE, it was not possible to configure a proxy, which prevented Single Sign-On (SSO) from functioning correctly.

**Resolution**

Proxy support for SSO has now been implemented. The required proxy parameters are documented in Infozone.

9.4.1.0

47655

XE-17115

Alarms

None

**Description**

Missing ‘Unreachable Execution Context’ alarm condition causes error when importing configuration from MediationZone 8.3.

**Resolution**

Added in the ‘Unreachable Execution Context’ alarm condition.

9.4.1.0

XE-17128

Couchbase

Vulnerability in Netty/Couchbase

**Description**

A vulnerability was detected impacting Netty libraries in Couchbase.

**Resolution**

This problem has now been fixed by upgrading Couchbase SDK to 3.8.1.

9.4.1.0

48100

XE-17607

Audit

Abnormal Amount Of Connections Being Created From Workflows With Multiple Database Forwarding Agents

**Description**

An unusually high amount of connections are being created from workflows with multiple database forwarding agents whenever the workflow runs.

**Resolution**

Applied the use of connection pools to the connections created from the database forwarding agents.

9.4.1.0

48152

XE-17709

Access Control

Max password history validation did not respect the value from password property mz.security.max.password.history

**Description**

Setting a value for the property mz.security.max.password.history does not work.

**Resolution**

Fixed the issue where the value was not being retrieved from the password property. The maximum password history will now be checked based on the value of the mz.security.max.password.history property.

9.4.1.0

48075

XE-17710

SFTP

SFTP agent with dummy private key will throw Null Pointer Exception during runtime

**Description**

If user is use an invalid private key in SFTP agent, null pointer exception will thrown during runtime.

**Resolution**

Handling the java native error, instead show some human readable error “The private key could not be parsed.”.

9.4.1.0

48147

XE-17743

Database Function

Standalone workflows that depend on the tableCreate function aborts while caching the misconfigured Cassandra Database Profile

**Description**

\*Description:\* Standalone workflows that depend on the tableCreate function will abort while caching the misconfigured Cassandra Database Profile. (e.g., a mandatory field is missing in the external reference file or a JDBC connection string of another database type is used) \*Resolution:\* A validation has been added to the Database Profile caching logic to ensure that profiles with no proper configuration will not be cached.

**Resolution**

9.4.1.0

48794

XE-17915

Upgrade

Configuration history not migrated from 8.3 to 9.x

**Description**

When upgrading MZ from version 8.3 to 9.x, the configuration history was not retained and was lost during the migration process.

**Resolution**

This issue has been resolved. The configuration history is now correctly migrated when upgrading from 8.3 to 9.x.

9.4.1.0

48044, 49070

XE-17920

Configuration Browser

In Legacy Desktop, Refresh Collapses Open Subfolders

**Description**

If you have subfolders enabled in the system, the Refresh in the Legacy Desktop Configuration Browser does not work correctly. Any expanded subfolders except for the top level folders are collapsed at refresh.

**Resolution**

This has now been fixed and a refresh will not collapse and expanded nodes

9.4.1.0

49035

XE-17923

System Import/Export

Workflow Group becomes invalid after system import

**Description**

Importing a workflow that already exists in the target environment—with the same name but a different configuration key—along with its associated workflow group could cause the workflow group to become invalid. This occurred because the importer did not recognize the different configuration key present in the target environment, leading to broken references within the workflow group.

**Resolution**

This issue has been resolved. When importing a workflow with the same name but a different configuration key, together with its workflow group, the importer now ensures that the workflow group references the existing configuration key in the environment.

9.4.1.0

48375

XE-18106

System Import/Export

MZSH systemexport crashes if Python interpreter is not set

**Description**

Description: Mzsh systemexport throws an error and aborts export if python interpreter is not set. Resolution: Mzsh systemexport is fixed and the result of the command is not affected by the state of python interpreter.

**Resolution**

9.4.1.0

48345

XE-18133

Web Services

Policy support in Web Services

**Description**

Username Token security feature was not working when WSDL used policy.

**Resolution**

Added support for Policy in WSDL files.

9.4.1.0

48448

XE-18242

Devkit

Date Functions Throw Runtime Exceptions

**Description**

If the time is not set when using the datatype date, it is set to 00:00:00 by default. This can cause issues with some historical DST that commenced at 00:00:00, as it’s an invalid time for certain dates (e.g. 1933-01-01 Asia/Singapore) when the lenient (mz.drdate.lenient) flag is false.

**Resolution**

An additional handling has been added so that if the default time 00:00:00 causes an issue when some historical date is used, it will be adjusted accordingly to avoid {{IllegalArgumentException}}.

9.4.1.0

48496

XE-18322

MZSH  
Pico

Topo Command With Strict JSON Does Not Support Variables

**Description**

When using the --strict-json option for the topo set command, then substitution variables such as {{${mz.home}}} are not correctly supported

**Resolution**

This handling of substitution variables has been fixed

9.4.1.0

48414

XE-18384

Web Services

Connection upgrade causes compatibility issue with SAP SOM

**Description**

In version 9.2, the new CFX library sends Web Services requests that attempt to upgrade the HTTP connection from HTTP/1.1 to HTTP/2. However, the SAP SOM server does not support this upgrade and responds with a 403 Forbidden error.

**Resolution**

The underlying HTTP client has been explicitly configured to use HTTP/1.1 only, preventing it from attempting to upgrade the connection to HTTP/2.

9.4.1.0

48460

XE-18487

UI Builder

Font Awesome causes delays when not in use

**Description**

When the UI Builder attempted to load Font Awesome icons without an internet connection — and no icons were actually in use — the Web UI experienced very slow loading times (over 30 seconds).

**Resolution**

Font Awesome will no longer be loaded if it is not being used by an icon UDR. This prevents unnecessary delays when the system has no internet access.

9.4.1.0

48479

XE-18504

Inter Workflow

Interworkflow with SAP HANA uses fixed pool size

**Description**

The Interworkflow agent has a fixed maximum data pool size when using SAP Hana storage. This limit does not respect the {{saphana.connectionpool.maxlimit}} Pico parameter or the {{sapdb.connectionpool.maxlimit}} DB profile setting, which can lead the workflow to abort.

**Resolution**

A new adjustable field, Connection Pool Size, has been added to the Interworkflow profile. It defines the size of the connection pool used by Interworkflow agents.

9.4.1.0

48671

XE-18521

Workflow Editor

Fix workflow editor route issues

**Description**

Workflow editor when changing route from ortogonal to bezier in legacy desktop, there will be two extra control points. Create workflow with route on Web desktop , and adding next route in legacy desktop will see a large number in the new route name.

**Resolution**

changing from ortogonal to bezier will now remove the two extra control points. new workflow route created on web desktop and edit in legacy desktop will now follow the increament, however, existing workflow that created on web ui will remain the same in the large route number.

9.4.1.0

00048559

XE-18529

SQL

NullPointerException handling in SQL Forwarding Agent

**Description**

When using the SQL Forwarding Agent to forward UDRs containing empty field values (e.g., byte, integer, short, long, float, double, char, boolean, BigInteger, or BigDecimal), a NullPointerException occurs when attempting to read a null value.

**Resolution**

Improved the agent to handle null values in fields (e.g., byte, integer, short, long, float, double, char, boolean, BigInteger, and BigDecimal) without causing a NullPointerException.

9.4.1.0

48740

XE-18532

Access Control  
System Statistics  
Web Desktop

Permission checking for some of the tools is missing.

**Description**

\*Description:\* Permission checking for some of the tools is missing. \*Resolution:\* Permission checking logic has been updated so that users without proper permission to certain tools will be redirected accordingly.

**Resolution**

9.4.1.0

48638, 48697

XE-18560

Aggregation

Incomplete cleanup in SQL Aggregation

**Description**

If a workflow using SQL Aggregation storage aborts during the endBatch phase, the aggregation table may not be fully cleaned up. This can result in leftover pending rows, which may accumulate over time and potentially impact database performance.

**Resolution**

Old temporary rows in the aggregation table are now always cleaned up the next time the workflow runs.

9.4.1.0

00048755

XE-18563

Workflow Editor

Route Style Not Persisted in Vaadin Desktop

**Description**

When choosing the global setting for route style, the value is not persisted and is reset to Bezier each time a workflow configuration is opened.

**Resolution**

Add persistence for the global route style to the saved on selection.

9.4.1.0

48738

XE-18567

System Statistics

Filtered System Statistics that encompass a period when there was no data for the Workflow, IllegalStateException will be thrown.

**Description**

\*Description:\* Filtered System Statistics that encompass a period when there was no data for the Workflow, IllegalStateException will be thrown. \*Resolution:\* The issue is fixed by ensuring that the default menu item (Throughput/s) is checked only when statistics are available for the selected Workflow/s.

**Resolution**

9.4.1.0

48794

XE-18568

Configuration Tracer  
Upgrade

Deleted configuration history not migrated from 8.3 to 9.x

**Description**

When upgrading MZ from version 8.3 to 9.x, deleted configuration history was not retained during the migration process. As a result, previously deleted configurations could not be restored using the Config Tracer.

**Resolution**

This issue has been resolved. Deleted configuration history is now correctly migrated during the upgrade from 8.3 to 9.x, allowing restoration through the Config Tracer.

9.4.1.0

48744

XE-18601

MZ Installation

Installation Reports Success Despite Platform Startup Failure

**Description**

\*Description:\* Prompt for password change is skipped and reported success despite installation failure (platform startup timeout), therefore poses a security risk. \*Resolution:\* A new error message has been introduced to explicitly notify users when the password change process cannot proceed due to platform startup failure. This ensures clarity and mitigates security risk.

**Resolution**

9.4.1.0

48454

XE-18624

Inter Workflow

Inter Workflow with Hana storage loses MIM files

**Description**

When multiple workflows are sending data to a single inter workflow and an inter workflow consumer is active at the same time, the cleanup procedure may delete the not yet consumed MIM file.

**Resolution**

The cleanup procedure was set to do the cleanup less aggressively to prevent removing not yet consumed MIM files.

9.4.1.0

48763, 47357

XE-18629

Documentation  
Reference Data Management

The properties “prefetchSize” and “maxRowsPerQuery” are not correctly documented and behave incorrectly.

**Description**

The properties “prefetchSize” and “maxRowsPerQuery” are not correctly documented and behave incorrectly. The "Export All Rows" (Export Database Table) functionality was not exporting the complete dataset. It was limited to exporting only the first 50,000 rows from the table.

**Resolution**

Changes have been made to ensure that {{prefetchSize}} is merely used to limit the number of rows the database returns in each network round trip. {{maxRowsPerQuery}} will determine the retrieved rows. The "Export All Rows" feature has been enhanced to retrieve and export the full contents of the table. If the table contains 100,000 rows, the “Export All Rows“ will now correctly include all 100,000 rows.

9.4.1.0

00048799

XE-18635

Execution Manager

Exception thrown when stopping workflow group from Execution Manager Detail View on on legacy desktop

**Description**

Exception thrown when stopping workflow group from Execution Manager Detail View.

**Resolution**

Improve the code and handle the exception, it will not be thrown.

9.4.1.0

XE-18672

Hadoop

Vulnerabiltiy in hadoop-shaded-guava Library

**Description**

The current version of hadoop-shaded-guava (1.1.1) has a vulnerability CVE-2023-2976.

**Resolution**

The hadoop-shaded-guava library is upgraded to 1.4.0 which does not have this vulnerability.

9.4.1.0

48743

XE-18681

MZ Installation

Platform startup timeout during installation caused by memory issue

**Description**

\*Description:\* Platform startup timeout during installation, probably due to memory issue \*Resolution:\* Increase timeout limits from 180 seconds → 300 seconds

**Resolution**

9.4.1.0

48858

XE-18682

Cassandra

Security vulnerability identified in Cassandra JDBC JAR due to jnr-posix library

**Description**

A security scan identified a potential vulnerability in the jnr-posix library (version 3.0.44), which was included as a dependency in the Cassandra JDBC JAR file.

**Resolution**

The jnr-posix dependency has been upgraded to version 3.1.20 to address the reported security vulnerability.

9.4.1.0

XE-18694

Aggregation

File Storage Aggregation May Fail Due To "Invalidated Storage"

**Description**

When you run aggregation with File Storage in realtime and are not committing to disk (and thus are running in “memory only” mode), then there are some scenarios where the aggregation agent may fail with an “Invalidated Storage” error. This can happen if you have ECs disconnecting and reconnecting, since there are problems in the aggregation service reconnect logic.

**Resolution**

The issue has been resolved and the aggregation workflow will work as expected after it has reconnected

9.4.1.0

48778

XE-18726

System Import/Export

Description: Unable to export the “Administrator” group using the System Exporter.

**Description**

The System Exporter tool did not include the “Administrator” access group when exporting system configurations.

**Resolution**

The System Exporter now includes the “Administrator” group in exports and imports. During import, the system checks that at least one group has an active local user with Execute/Write permission to the “Access Controller” application, and assigns this permission to the “Administrator” group if needed. A new property, {{mz.group.administrator.reset}}, has also been added to restore default permissions to the “Administrator” group if required.

9.4.1.0

48887

XE-18745

HTTP/2

HTTP/2 server agent doesn't decode gzip-formatted post requests.

**Description**

Post requests in gzip format are not decoded and shows unreadable characters.

**Resolution**

Added the support for handling gzip-formatted post requests.

9.4.1.0

48904

XE-18749

Core  
Liquibase  
Ultra

The column size of dest\_obj\_id in the mz\_reference table is too small to store UDR Types with long names.

**Description**

The column size of dest\_obj\_id in the mz\_reference table is too small to store UDR Types with long names.

**Resolution**

The column size in this table has been increased.

9.4.1.0

XE-18751

Jetty

Vulnerability in Jetty

**Description**

A vulnerability was detected in the Jetty library.

**Resolution**

This problem was now been fixed by updating the Jetty library to version 12.0.22.

9.4.1.0

XE-18772

Aggregation

Aggregation "Force Read Only" Flag Does Not Work With SQL Storage

**Description**

When using SQL Storage in the aggregation profile, the “Force Read Only” option in the aggregation agent does not work correctly. Sessions may be updated even with this option set.

**Resolution**

This has now been fixed

9.4.1.0

49025, 49058

XE-18804

Dup UDR

Duplicate UDR workflow aborted due to “Unable to load heap” error.

**Description**

Workflows could abort with the error “Unable to load heap where longFilename” due to missing data in the database caused by a timing issue during record processing.

**Resolution**

Fixed a data handling issue to ensure required data is always present when saving to the database, preventing workflow failures. After this fix is applied, any existing duplicate UDR cache should be cleared in order to remove any erroneous data from the cache, before triggering the workflow again.

9.4.1.0

48941

XE-18854

Database Function

SqpPrepSelect function is not returning proper SQL exception on failure

**Description**

\*Description:\* In case of some errors returned by a DB, the primary error message is masked by MZ generated error message. \*Resolution:\* All error messages are displayed in system log, so no information is lost in case of error.

**Resolution**

9.4.1.0

49054

XE-18882

UI Builder

UI Builder page hangs when using colored LineAwesome icon

**Description**

A UI Builder page could become unresponsive when displaying a menu item that uses a LineAwesome icon with a color applied. Removing the color allowed the page to load as expected.

**Resolution**

The issue was resolved by updating the UI Builder to correctly handle multiple style attributes on LineAwesome icons.

9.4.1.0

XE-18891

Git Support

JGIT Upgraded due to CVE

**Description**

A critical CVE was detected in the Apache JGit library.

**Resolution**

While there was no immediate impact, Apache JGit has been upgraded to version 7.3 which mitigates the potential vulnerability

9.4.1.0

49145

XE-18921

Inter Workflow

Thread leak and connection leak in Inter workflow with Hana DB storage

**Description**

If an IWF with DB storage was used on EC and all workflows utilizing it were stopped, connections and the cleanup thread left in memory would cause connection, FD and thread leaks. The leak will eventually clean itself up as the timeout for unused connections kicks in and does the cleanup; however, if the workflows are started frequently, the leak may cause EC to hit FD or the thread limit configured on a host, causing a crash or WFs abort.

**Resolution**

The immediate cleanup was implemented and kicks in in case no producer or consumer is active, removing all unused threads and DB connections.

9.4.1.0

49062

XE-18966

System Log

The content is improperly formatted when printing the System Log on a Windows machine.

**Description**

: The content is improperly formatted when printing the System Log on a Windows machine.

**Resolution**

: This problem appears to be due to an issue with the font. The default logical font is now changed, and it has been changed to “monospaced” by default. The font is also changeable using the property “mz.syslog.font” on the Legacy Desktop.

9.4.1.0

XE-18990

Google Cloud PubSub

Vulnerabilities in Google Libraries

**Description**

CVE-2025-52999 was reported in a Google third party library dependency.

**Resolution**

The Google third party library dependency has now been upgraded and the vulnerability removed.

9.4.1.0

XE-19070

Core

None

**Description**

A high-severity CVE-2025-5878 was detected in ESAPI. While only HTML encoding is used, ESAPI is end-of-life.

**Resolution**

ESAPI has been upgraded in core to mitigate the potential vulnerability.

9.4.1.1

XE-19070

Core

Upgrading the ESAPI

**Description**

A high-severity CVE-2025-5878 was detected in ESAPI. While only HTML encoding is used, ESAPI is end-of-life.

**Resolution**

ESAPI has been upgraded in core to mitigate the potential vulnerability.

9.4.1.1

49147

XE-19177

Codeserver

Using mzsh system restart on Many ECs Causes ECs to Fail to start

**Description**

When restarting a large number of ECs with many workflows using the mzsh system restart command, some ECs may fail to start due to a race condition. Setting the pico.system.command.concurrency property to 2 instead of 4 serves as a workaround.

**Resolution**

This problem has now been fixed by rewriting the restart logic for the mzsh system restart command, and restarting a large number of ECs with many workflow should work without having to change the value of the pico.system. command .concurrency property.

9.4.1.1

49244

XE-19195

APL, Logging

APL Logging using PatternLayout not Displayed Post Upgrade

**Description**

When having an APL Logging configuration that uses PatternLayout and then upgrading from 9.3.x to 9.4.x, the log will show an error message and not the log entry.

**Resolution**

This problem has now been fixed and APL Logging using PatternLayout will be displayed correctly in the logs post upgrade.

9.4.1.1

XE-8343

Data Veracity

The Data Veracity Filters do not automatically refresh when the page is reopened for the second time

**Description**

The Data Veracity Filters do not automatically refresh when the page is reopened for the second time.

**Resolution**

The issue is fixed. Data Veracity now loads the latest filters each time it is reopened.

9.4.1.1

49245

XE-19308

PCC

Functionality Missing when Creating PCC Products

**Description**

When creating PCC products, certain functionality is missing when configuring the fields.

**Resolution**

The Create PCC Product screen has been reworked to fix these issues.

9.4.1.1

49245

XE-19464

PCC

Validation of Start/Stop Dates Missing for PCC Products

**Description**

When creating a new PCC product, there is no validation of the Validity Start and Validity Stop fields to prevent products with Stop dates occurring before the Start dates being created.

**Resolution**

This problem has now been fixed by adding date-range validations on the Validity Start and Stop fields so you cannot set an invalid date sequence.

9.4.1.2

49425

XE-19607

Core

System Log Incorrectly Reports License Violation Error

**Description**

The license entry “PCC Base” is not included in the feature mapping and so is not detected as licensed by the license server, even though it is enabled in the system as a dependent package. This can cause incorrect license violation messages in the System Log.

**Resolution**

The license server has now been updated to perform license checks against runtime dependency packages to fix this problem and prevent similar problems from occurring.

9.4.1.2

49483

XE-19736

APL

Performance Issues In APL Logging Support

**Description**

There was some performance issues with using the log.\* logging functions in APL. There was unnecessary synchronization causing lock contention and a couple of other minor performance issues.

**Resolution**

These performance issues have been fixed.

9.4.1.2

49481

XE-19783

APL

APL Logging Configuration Can Not Be Configured Per Workflow

**Description**

When configuring APL logging through the property files under $MZ\_HOME/etc/logging, it is not possible to configure log level per folder, workflow, or agent. Only top level configuration is possible.

**Resolution**

It is now again possible to override log level per folder, workflow, or agent as described in the user documentation.

9.4.1.2

49272

XE-19934

Data Veracity

Added a check during import to trigger a prompt if the same filter name with different content exists

**Description**

Importing existing filter does not override the filter content.

**Resolution**

Added a check during import to trigger a prompt if the same filter name with different content exists.

9.4.1.3

46934

XE-20140

PCC

PCC Configuration Refresh is not Retried if it Fails

**Description**

If PCC configuration update for an EC fails due to any reason, it is not retried. This leads to possibility of workflows running with outdated PCC configuration in cache.

**Resolution**

This is fixed with retrying the update until success. Also a proper message is logged in case of issues during updates.

9.4.1.3

49792, 49850

XE-20097

Database Agents

TXN\_ID Got too Large to Store in DB Using INT as Data Type

**Description**

Generated TXN\_ID have gotten too large to store into the database using the INTEGER data type.

**Resolution**

Updated the column to use BIGINT for a much higher ceiling.

9.4.1.4

49890

XE-20420

SAP Java Connector Uploader

JCo Agent Does not Support cancelBatch

**Description**

The JCo Agent is not designed to support cancelBatch. Therefore the workflow will be aborted when there are any errors encountered in this agent. This also causes a backlog that is unable to process the next batch of the file.

**Resolution**

The JCo Agent is now enhanced to support cancelBatch, when encountering SAP ABAP Exceptions. This can can be configured using workflow properties.

9.4.1.4

49870

XE-20423

PCC

Many search fields and unhandled NPE in PCC Bucket UI

**Description**

When searching for the subscriber, the number of search field increases, and there are unhandled NullPointerExceptions when any of the key values are null.

**Resolution**

The UI issue has been resolved by ensuring that null values are handled and that the search field is not automatically added when navigating the UI.

9.4.1.4

48619

XE-17766

Aggregation, SAP HANA, Postgres Database

Large Batches Or Many Timeouts May Cause OOM

**Description**

When you have a large number of UDRs in a batch, or when you have a large number of sessions timing out at the end of a batch, you may get an Out of Memory error.

**Resolution**

This problem has been fixed by flushing the internal cache to the SQL database if it grows larger than the cache size defined in the Aggregation profile. The sessions that have timed out will be fetched from the SQL database in chunks no larger than the fetch size defined in the Aggregation profile.

9.4.1.4

48378, 48431

XE-18559

Aggregation

Default Column Size Too Small

**Description**

The default column size for the Session ID column in SQL Aggregation is too small and often has to be manually increased.

**Resolution**

The default Session ID column size in SQL Aggregation has been increased.

9.4.1.4

XE-16484

Events

Cross-Site Scripting (XSS) Mitigation

**Description**

A cross-site scripting (XSS) vulnerability was identified in how certain internal system outputs were rendered when specific configurations were enabled. In affected versions, unescaped content could lead to script execution in the browser under certain circumstances.

**Resolution**

This issue has been resolved by ensuring that all relevant content is properly sanitized before rendering. Script execution is no longer possible in these scenarios, and all user-facing and internal outputs now follow strict HTML encoding standards.

9.4.1.4

49480

XE-19510

EC Groups

Prepared Statement Handling Causing Memory Cleanup Bottleneck

**Description**

Improper handling of prepared statements caused the memory cleaning task to slow down under heavy traffic. This resulted in memory being allocated faster than it could be freed, leading to increased memory usage due to a lock bottleneck.

**Resolution**

Prepared statement handling has been corrected to ensure memory is freed promptly without blocking. This eliminates the lock bottleneck and improves memory management under load.

9.4.1.4

49552, 49556

XE-19946

HTTP/2

HTTP2 Client Idle Timeout Is Not Configurable

**Description**

MediationZone does not set any value into HttpClient.setIdleTimeout(), the default value in the object is 30 seconds.

**Resolution**

Added a new field on the HTTP2 Client agent so that the user can configure a value for IdleTimeout in the workflow. The user-configured value will be injected into HttpClient.setIdleTimeout() when the agent is executed.

9.4.1.5

49863

XE-20331

Web Services

Web Service Provider Agent Class Loader Issue

**Description**

When the Web Service Provider Agent runs on an Execution Context with the system property pico.classloader.use\_old\_generation\_loader set to ‘true’, the response returned to clients is a SOAP fault. This is caused by a classloading problem on the server side, resulting in a misconfigured web service.

**Resolution**

Server-side classloading has been corrected, ensuring the web service is now properly configured.

9.4.1.5

49657,49937

XE-20081

Aggregation

Exception Handling Broken for Aggregation Profile with File Storage

**Description**

For some exceptional error cases, the error handling in the aggregation agent is incorrect, and the aggregation lock can fail to be released even though the workflow has aborted. In that scenario, the only workaround to release the lock is to restart the EC.

**Resolution**

The error handling has been fixed to ensure that any lock taken is properly released.

9.4.1.5

49814

XE-20712

Aggregation

Aggregation Agent Performance Issue with PostgreSQL

**Description**

Aggregation agents using PostgreSQL storage experience performance degradation when handling millions of sessions.

**Resolution**

Performance has been improved through query optimization and enhanced indexing.

9.4.1.5

50229

XE-21058

Aggregation

Potential Thread Safety Issues In Aggregation SQL Storage

**Description**

There were some thread safety issues in the Aggregation SQL Storage that could potentially cause inconsistencies in the sessions written to the table.

**Resolution**

The identified issues have been fixed so that the writing of session data should now be thread safe under concurrent session updates.

9.4.1.5

XE-20978

Upgrade, Web Services

Web Service Profile Missing After Upgrade

**Description**

After upgrading from MZ 8.3 to version 9.2.3.0 or 9.4.1.0, Web Service profiles are missing from the system.

**Resolution**

This issue has been resolved. Upgrades are completed without loss of configuration, and Web Service profiles are retained.

9.4.1.6

50173

XE-21070

SSO

SSO Login Issues After MZ Upgrade

**Description**

In newer MediationZone versions, there is a limit on the request buffer size. When the Authorization header is large due to a long access token, it can exceed the default limit of 4096 bytes and cause an error when logging in using SSO. This affects versions after 9.3.3.0 and 9.4.1.0.

**Resolution**

New properties, "auth.oidc.request.max.buffer.size" and "auth.oidc.response.max.buffer.size", have been added, allowing you to adjust the request and response buffer sizes as required.

9.4.1.6

50415

XE-21468

JSON Decoder

JSON Decoding Fails on Empty Objects in UDR Fields

**Description**

JSON decoding in APL or Ultra could previously fail if a UDR field was decoded from an empty JSON object (“{}”). This resulted in an error message: “No field from target UDR was found.”

**Resolution**

Empty JSON objects (“{}”) are now correctly interpreted as UDRs populated with default values.

9.4.1.6

50388

XE-20822

Upgrade

Upgrade Timeout Caused by Configuration Regeneration

**Description**

The configuration regeneration during the upgrade can take a considerable amount of time, especially when upgrading from MZ8.3. This causes the upgrade to timeout.

**Resolution**

The upgrade process will now use pico.startup.timeout as the timeout value. This allows the administrator to tune the timeout value for an environment with a large number of configurations, as it takes a considerable amount of time to regenerate them.

9.4.1.7

50450

XE-20371

Configuration Server

Performance Issue When Saving Configurations

**Description**

There is a performance problem when updating configurations on systems where there are workflow packages installed. This is due to the workflow packages being repeatedly scanned during configuration validation and recompilation.

**Resolution**

The issue has been fixed so that the configuration server just uses cached information for configuration metadata

9.4.1.8

50508

XE-19266

REST API

Missing Fields in OPS API Endpoint Responses

**Description**

The OPS API endpoints for Workflows and Workflow Groups are missing some fields in the response output.

**Resolution**

The OPS API endpoints for Workflows and Workflow Groups have been updated to include the missing fields (state, enabled, action) in the response output. Additionally, the Workflow Groups endpoints have been enhanced to support workflow group key as a parameter.

9.4.1.9

XE-21697

REST API, Workflow Group

Workflow Groups OPS API Returns Old Name

**Description**

When members of a workflow group change the name of their workflow, the response from the OPS API Workflow Groups endpoint returns the old workflow name instead of the updated one.

**Resolution**

The workflow name retrieval logic has been updated to ensure the OPS API Workflow Groups endpoint retrieves the latest workflow name.

9.4.1.10

50390 50445 50795

XE-21430

ECS

ECS Maintenance Leaves Orphaned Batch Files

**Description**

The SystemTask.ECS\_Maintenance workflow does not fully remove old reprocessed ECS batch entries. After it runs, the entries are no longer visible in ECS Inspector, but their batch files remain in $MZ\_HOME/ecs.

**Resolution**

The fix ensures that future SystemTask.ECS\_Maintenance runs remove the ECS batch files in $MZ\_HOME/ecs for the relevant entries. However, any leftover batch files from previously partially cleaned entries (no longer visible in ECS Inspector) must be removed manually.

9.4.1.11

00050855

XE-22348

Aggregation

Synchronized Collection Fails In MZTagged Format

**Description**

If you create maps or lists in APL using the listCreateSync or listMapSync variants, then this breaks if the data is serialized on the MZTagged format. This also affects for example aggregation session data.

**Resolution**

This serialization scheme has been fixed to handle all collection types.

9.4.1.11

50642

XE-22127

System Import/Export

Single Invalid Workflow Instance Makes it Impossible To Run a Workflow

**Description**

It could happen that if after importing an export any workflow instance became invalid the whole workflow template was considered as invalid making it impossible to run any instance.

**Resolution**

The logic to set workflow status has been fixed and it is now possible to run a valid instance regardless of other workflows being invalid.

9.4.1.11

50816

XE-22355

Workflow Bridge

Real-time Workflow Bridge Freezes When Processing A Large ConsumeCycleUDR

**Description**

When a large volume of data is sent back from the Realtime Workflow Bridge Collector, the Batch Workflow Bridge Forwarding agent may send a DrainCycleUDR and an answer to it before all the ConsumeCycleUDR has been replied. This will cause the Batch Workflow Bridge Forwarding agent to become stuck until the response timeout is reached.

**Resolution**

Tracking has been implemented so that the Batch Workflow Bridge Forwarding agent checks the number of ConsumeCycleUDR sent before sending the DrainCycleUDR.

9.4.1.12

49937

XE-22178

Aggregation, Workflow Group

Backlog Handling Can Cause Workflow Start to Crash

**Description**

The backlog handling in some batch forwarding agents, such as FTP and SFTP, can cause the workflow start to fail. This can also cause problems in the workflow shutdown logic, which may, for example, prevent the aggregation lock from being released. This problem is timing-dependent and typically happens when the ‘initialize’ step is slow for some reason.

**Resolution**

The workflow startup logic has now been fixed and will work regardless of the timing between the backlog and startup threads.